---
layout: post
title: "Which translations are stale? Fingerprints and delta sync in Django"
description: "django-parler and django-modeltranslation store translations, but not which version of the source they were made from. A small pattern that answers \"what is stale?\" exactly: fingerprint the source, remember it, compare."
reading_time: 9
category: content-systems
related_reads:
  - keeping-it-translated
  - plugin-architecture-is-editor-experience
---
Your Django site has content in three languages. Someone edits the English product
description. Which translations are now out of date?

If you use django-parler or django-modeltranslation, the honest answer is usually "we don't
know". Both store translations very well. Neither remembers *which version of the source* a
translation was made from. And without that, "stale" is a guess.

This article shows a small pattern that answers the question exactly, whatever the storage:
**fingerprint the source, remember the fingerprint with each translation, compare**. It's
about 60 lines of Django, and the same idea is what `.po` files have done for UI strings for
decades with the *fuzzy* flag.

## The idea in one sentence

When you write a translation, store a hash of the source text it was based on. Later, a
translation is **stale** when that stored hash differs from the hash of the current source.

That's it. Everything else is details, and the details are where it goes wrong.

## Step 1: a fingerprint that ignores noise

A naive `sha256(text)` marks translations stale when an editor adds a trailing space or a CMS
re-wraps a paragraph. Editors will learn to ignore your stale list within a week. So normalize
first, but only what doesn't change meaning:

```python
import hashlib
import re
import unicodedata

_SPACES = re.compile(r"[ \t]+")
_WHITESPACE = re.compile(r"\s+")


def fingerprint(text, fmt="plain"):
    """A stable hash of what the text says, ignoring how it's spaced."""
    text = unicodedata.normalize("NFC", text or "")
    text = text.replace("\r\n", "\n").replace("\r", "\n")
    if fmt == "html":
        text = _WHITESPACE.sub(" ", text).strip()
    else:
        lines = [_SPACES.sub(" ", line).rstrip() for line in text.split("\n")]
        text = "\n".join(lines).strip()
    return hashlib.sha256(text.encode("utf-8")).hexdigest()
```

What this treats as the same text:

- `"Café"` typed as one character or as `e` plus a combining accent (Unicode NFC);
- Windows and Unix line endings;
- double spaces, tabs and trailing spaces; whitespace and blank lines at the start and end;
- in HTML, any whitespace run, including line breaks (browsers render them the same).

What it deliberately treats as different:

- a blank line between paragraphs in plain text or Markdown (that's structure);
- anything inside HTML tags. **Don't re-serialize HTML before hashing.** It's tempting to parse
  and pretty-print it for a "canonical" form, but parsers differ between versions, and a
  library upgrade would mark every translation on your site stale at once. Hash the markup as
  stored; if an editor reorders attributes, that one field is stale, which is honest.

```python
assert fingerprint("Hello  world \n") == fingerprint("Hello world")
assert fingerprint("<p>Hi\n  there</p>", "html") == fingerprint("<p>Hi there</p>", "html")
assert fingerprint("a\n\nb") != fingerprint("a\nb")
```

One more rule: once you've stored fingerprints, **freeze the normalization**. Changing it later
changes every hash. If you must, version it.

## Step 2: remember what each translation was based on

One small table, independent of how translations are stored:

```python
from django.contrib.contenttypes.models import ContentType
from django.db import models


class TranslationRecord(models.Model):
    """Which source text a translation was made from."""

    content_type = models.ForeignKey(ContentType, on_delete=models.CASCADE)
    object_id = models.CharField(max_length=64)
    field = models.CharField(max_length=100)
    language = models.CharField(max_length=15)
    based_on = models.CharField(max_length=64)  # fingerprint of the source

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["content_type", "object_id", "field", "language"],
                name="one_record_per_translation",
            )
        ]
```

Whenever a translation is written, whether by a person, a script or an engine, record the
source it was made from:

```python
def record_translation(obj, field, language, source_text, fmt="plain"):
    TranslationRecord.objects.update_or_create(
        content_type=ContentType.objects.get_for_model(obj),
        object_id=str(obj.pk),
        field=field,
        language=language,
        defaults={"based_on": fingerprint(source_text, fmt)},
    )
```

The important word is *whenever*. If editors also translate by hand in the admin, hook this into
the admin save (or a `pre_save` comparing old and new values) so their translations are recorded
too. A translation without a record is **unknown**, not up to date.

## Step 3: read the source, whatever the storage

parler and modeltranslation store translations differently: parler in a separate table with a
row per language, modeltranslation in extra columns (`title_de`, `title_fr`). A tiny adapter
hides that:

```python
def translatable_fields(model):
    if hasattr(model, "_parler_meta"):  # django-parler
        return list(model._parler_meta.get_all_fields())
    from modeltranslation.translator import translator  # django-modeltranslation

    return list(translator.get_options_for_model(model).fields)


def text_in(obj, field, language):
    if hasattr(obj, "_parler_meta"):  # django-parler
        from parler.models import TranslationDoesNotExist

        try:
            return getattr(obj.get_translation(language), field) or ""
        except TranslationDoesNotExist:
            return ""
    from modeltranslation.utils import build_localized_fieldname

    return getattr(obj, build_localized_fieldname(field, language)) or ""
```

Careful with parler's convenient getters: `safe_translation_getter()` falls back to the default
language when a translation doesn't exist. That's right for rendering a page and wrong here: a
missing French title would come back as the English one and never show up as missing.
`get_translation()` doesn't fall back.

## Step 4: compute the state

```python
def translation_states(obj, source_language, languages, formats=None):
    """Yield (field, language, state) with state ok / stale / missing / unknown.

    `formats` maps fields to their fingerprint format ("html" for rich text), the same one
    used in `record_translation`; everything else is "plain".
    """
    formats = formats or {}
    records = {
        (r.field, r.language): r.based_on
        for r in TranslationRecord.objects.filter(
            content_type=ContentType.objects.get_for_model(obj), object_id=str(obj.pk)
        )
    }
    for field in translatable_fields(type(obj)):
        current = fingerprint(text_in(obj, field, source_language), formats.get(field, "plain"))
        for language in languages:
            based_on = records.get((field, language))
            if not text_in(obj, field, language):
                state = "missing"
            elif based_on is None:
                state = "unknown"
            elif based_on != current:
                state = "stale"
            else:
                state = "ok"
            yield field, language, state
```

Run it over a queryset and you have the list editors need: "French: 12 fields stale, 3
missing". For a few thousand objects, computing on the fly is fine. For more, also store the
*current* source fingerprint per field when the source is saved, and the stale query becomes a
database join: `record.based_on != source.fingerprint`.

Two properties fall out for free, and both matter to editors:

- **Reverting is safe.** If an editor changes the English text and then changes it back, the
  fingerprint matches again and the translation is current. Nothing was overwritten.
- **Stale is computed, never stored.** There's no flag to forget to reset. The state can't
  drift from the content.

## Step 5: delta sync, not "translate everything"

With states, retranslation becomes a delta: send only `stale` and `missing` fields to the
translator, write the results, record the new fingerprints. On a site where 2 % of content
changed, that's 2 % of the cost and 2 % of the review work.

Two rules from experience:

1. **Never call a translation API from `save()`.** Signals should only mark objects as changed.
   Do the network work in a management command, a cron job or a task queue. An editor's save
   should never wait for, or fail because of, a translation service.
2. **Write results as drafts or suggestions**, not as live content. Stale detection tells you
   *what* to retranslate; it says nothing about whether the machine got it right.

## Where this gets hard

The pattern above handles flat model fields. Real sites add three complications.

**Granularity.** A fingerprint per field means one edited sentence makes the whole field
stale. For a title that's right. For a long rich-text body, you can split into paragraphs or
blocks and fingerprint each, at the cost of needing stable identities for them.

**Stable identities in structured content.** In django CMS, a page is a tree of plugins per
language, and plugin IDs change whenever a new version is created. In Wagtail, StreamField
blocks have UUIDs, but nested blocks and rich-text entities need care. "This field" has to
mean the same thing across versions and languages, or every new version looks like brand new
content.

**Existing translations.** On a site that's already multilingual, you have translations but
no records. Everything starts as `unknown`. You can trust them all once (record today's
fingerprints as the baseline) or match them by structure.

## How Ponyglot does it

Disclosure: I'm also working as a django CMS fellow, and Ponyglot is my own project, not a django CMS
Association product.

Ponyglot is this pattern, built out across content types. Its connectors (django CMS,
Wagtail, django-parler, django-modeltranslation) turn every translatable field or block into a
**segment** with a stable key, for example `plugin:3f9a1c2e7b4d8a10:body` for a django CMS
plugin field: a key of its own rather than the plugin's database ID, so it follows the plugin
across versions and languages. The fingerprint rules are the
ones above (NFC, line endings, whitespace; markup hashed as stored), frozen as part of the API.

Saving only marks objects as changed; `python manage.py ponyglot sync` pushes snapshots and
pulls results, from cron or a worker. Each segment has one of five states per language:
up to date, stale, in review, missing, or held back by QA checks. Per unit, it looks like this:

```text
$ python manage.py ponyglot status djangocms:cms.pagecontent:1
```

```
Home (en)  /en/
3 of 3 segments need work
segment                      DE      FR
title                        stale   ·
meta_description             ✓       ·
plugin:8ed0c08039b04115:body ·       ·
```

Legend: ✓ up to date · missing; stale, review and ! (held back by QA) appear as shown.

"Translate stale & missing" sends only those segments, after a cost estimate, and results
arrive as drafts in django CMS and Wagtail, or as suggestions with a diff for parler and
modeltranslation models. Nothing is published without an editor.

We're onboarding a small group of agencies and product teams. If you've built something like
this yourself, I'd especially like to compare notes:
[ponyglot.app](https://ponyglot.app/?ref=blog-stale-fingerprints).
