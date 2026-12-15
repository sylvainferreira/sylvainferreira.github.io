---
page_id: publications
layout: page
permalink: /publications/
title: publications
description: publications par ordre chronologique inverse.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

<h2 class="bibliography">À paraître</h2>

{% bibliography -f in_progress --group_by none %}

</div>
