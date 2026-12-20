---
id: default
name: Default
version: 1.0.0
author: ZotLit
description: The built-in format for literature notes.
contract: 3
filename: |
  {{ zt.citationKey | default: zt.DOI | default: zt.title | default: zt.key }}{% suffix %}
language: liquid
frontmatter:
  - key: title
    expr: zt.title
    merge: replace
  - key: author(s)
    expr: 'zt.authorsShort'
  - key: paper_doi
    expr: 'zt.DOI'
  - key: journal
    expr: zt.publicationTitle
  - key: citekey
    expr: zt.citationKey
    merge: replace
  - key: concept(s)
    value: ""
  - key: project(s)
    value: ""
  - key: aliases
    expr: zt.citekey
---


## Paper Annotations

{% for annotation in zt.annotations %}
{% render_annotation annotation %}
{% endfor %}



--- zotlit:annotation ---
{%- case zt.colorName -%}
  {%- when "yellow" -%}
    {%- assign callout_type = "finding" -%}
    {%- assign callout_label = "Key Finding" -%}
  {%- when "green" -%}
    {%- assign callout_type = "concept" -%}
    {%- assign callout_label = "Concept / Method" -%}
  {%- when "red" -%}
    {%- assign callout_type = "critique" -%}
    {%- assign callout_label = "Critique" -%}
  {%- when "orange" -%}
    {%- assign callout_type = "question" -%}
    {%- assign callout_label = "Question" -%}
  {%- when "purple" -%}
    {%- assign callout_type = "idea" -%}
    {%- assign callout_label = "Idea / Connection" -%}
  {%- else -%}
    {%- assign callout_type = "note" -%}
    {%- assign callout_label = "Note" -%}
{%- endcase -%}
{%- assign page_num = zt.pageLabel | default: zt.page | append: "" | strip -%}
{%- if page_num != "" -%}
  {%- assign callout_title = callout_label | append: " · p. " | append: page_num -%}
{%- else -%}
  {%- assign callout_title = callout_label -%}
{%- endif -%}
{%- assign img_embed = zt.imgLink | embed | replace: "![[content/", "![[" | strip -%}
{%- assign clean_text = zt.text | default: "" | strip -%}
{%- assign clean_comment = zt.comment | default: "" | strip -%}
{%- if img_embed != "" or clean_text != "" -%}
{% bq %}
[!{{ callout_type }}] {{ callout_title }}
{% if img_embed != "" %}{{ img_embed }}{% endif %}{% if img_embed != "" and clean_text != "" %}

{% endif %}{% if clean_text != "" %}{{ clean_text }}{% endif %}
{% endbq %}
{%- if clean_comment != "" %}

{{ clean_comment }}
{%- endif -%}
{%- elsif clean_comment != "" -%}
{% bq %}
[!{{ callout_type }}] {{ callout_title }}
{{ clean_comment }}
{% endbq %}
{%- endif -%}
