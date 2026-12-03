---
layout: default
title: Projects
nav_key: projects
description: Selected projects by Fabian Braun, centered on django CMS, reusable applications, and automation.
permalink: /projects/
---

<header class="page-header">
  <div class="page-heading">
    <div>
      <p class="eyebrow">Projects</p>
      <h1>Ideas made concrete.</h1>
    </div>
    <p class="lede">A curated selection of long-term product work and focused experiments. The point is not the inventory; it is the architectural idea each project tests.</p>
  </div>
</header>

<section class="section">
  <div class="project-grid">
    <article class="project-card">
      <p class="eyebrow">Stewardship</p>
      <h2>django CMS</h2>
      <p>Long-term stewardship of a complex open-source product, spanning architecture, product direction, ecosystem development, releases, and the practical work of keeping a community-built system coherent.</p>
      <div class="project-links">
        <a class="text-link" href="https://www.django-cms.org/">Project site&nbsp; ↗</a>&nbsp;&nbsp;
        <a class="text-link" href="https://github.com/django-cms/django-cms">GitHub&nbsp; ↗</a>
      </div>
    </article>
    <article class="project-card">
      <p class="eyebrow">Component architecture</p>
      <h2>djangocms-frontend</h2>
      <p>Separating editorial component structure from frontend implementation, so teams can build reusable components without binding content to one CSS framework or design system.</p>
      <div class="project-links">
        <a class="text-link" href="https://github.com/django-cms/djangocms-frontend">GitHub&nbsp; ↗</a>
      </div>
    </article>
    <article class="project-card">
      <p class="eyebrow">Application boundaries</p>
      <h2>djangocms-custom-content</h2>
      <p>Making Django applications editable without turning them into CMS applications—preserving the application model while exposing the right parts to editors.</p>
      <div class="project-links">
        <a class="text-link" href="https://github.com/fsbraun/djangocms-custom-content">GitHub&nbsp; ↗</a>
      </div>
    </article>
    <article class="project-card">
      <p class="eyebrow">Composable publishing</p>
      <h2>djangocms-stories</h2>
      <p>A lean foundation for multilingual storytelling that combines django CMS placeholders with specialized applications for workflows such as versioning and moderation.</p>
      <div class="project-links">
        <a class="text-link" href="https://github.com/django-cms/djangocms-stories">GitHub&nbsp; ↗</a>
      </div>
    </article>
    <article class="project-card">
      <p class="eyebrow">Reusable interaction</p>
      <h2>djangocms-form-builder</h2>
      <p>Treating forms as reusable content objects: editors compose them with familiar components while applications retain control of validation, actions, and business logic.</p>
      <div class="project-links">
        <a class="text-link" href="https://github.com/django-cms/djangocms-form-builder">GitHub&nbsp; ↗</a>
      </div>
    </article>
    <article class="project-card">
      <p class="eyebrow">Structured documents</p>
      <h2>django-xrechnung</h2>
      <p>A reusable Django application for issuing and receiving XRechnung e-invoices—treating an incoming invoice as untrusted input, legal evidence, and business data at once.</p>
      <div class="project-links">
        <a class="text-link" href="https://codeberg.org/fsbraun/django-xrechnung">Codeberg&nbsp; ↗</a>&nbsp;&nbsp;
        <a class="text-link" href="{{ '/writing/receiving-and-parsing-xrechnung-invoices-in-django/' | relative_url }}">Article&nbsp; →</a>
      </div>
    </article>
    <article class="project-card experimental">
      <h2>djangocms-automation</h2>
      <p>Exploring how workflows, automation, and AI agents can become composable application capabilities.</p>
      <div class="project-links">
        <a class="text-link" href="https://github.com/fsbraun/djangocms-automation">GitHub&nbsp; ↗</a>
      </div>
    </article>
  </div>
</section>

<section class="section">
  <div class="section-heading">
    <div>
      <p class="eyebrow">Also maintained</p>
      <h2>Projects I maintain</h2>
    </div>
    <div>
      <p>Core packages for multilingual content, editorial workflows, and reusable content components.</p>
      <div class="other-projects">
        <a href="https://github.com/django-cms/djangocms-versioning">djangocms-versioning</a>
        <a href="https://github.com/django-cms/djangocms-moderation">djangocms-moderation</a>
        <a href="https://github.com/django-cms/djangocms-text">djangocms-text</a>
        <a href="https://github.com/django-cms/djangocms-link">djangocms-link</a>
        <a href="https://github.com/fsbraun/djangocms-markdown">djangocms-markdown</a>
        <a href="https://github.com/fsbraun/djangocms-katex">djangocms-katex</a>
        <a href="https://github.com/fsbraun/djangocms-simple-admin-style">djangocms-simple-admin-style</a>
        <a href="https://github.com/fsbraun/djangocms-timed-publishing">djangocms-timed-publishing</a>
        <a href="https://github.com/django-parler/django-parler">django-parler</a>
      </div>
    </div>
  </div>
</section>

{% include newsletter-signup.html %}
