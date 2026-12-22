---
layout: default
title: "Xin Xin Ming: libro y comentarios verso a verso"
description: "Lectura web del Xin Xin Ming con comentarios, versos y materiales de apoyo de Daizan Soriano."
permalink: /xin-xin-ming/
image: /assets/images/2025/portada_xinxinming.png
---

<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Book",
    "name": "Xin Xin Ming",
    "description": {{ page.description | jsonify }},
    "url": {{ page.url | absolute_url | jsonify }},
    "image": {{ site.xinxinming_meta.cover_image | absolute_url | jsonify }},
    "inLanguage": {{ site.lang | default: "es" | jsonify }},
    "author": {
      "@type": "Person",
      "name": "Daizan Soriano",
      "url": {{ '/about/' | absolute_url | jsonify }}
    }
  }
</script>

<section class="archive">
  <p class="post-meta">Libro</p>
  <h1>Xin Xin Ming</h1>
  {% if site.xinxinming_meta.cover_image %}
    <figure class="xxm-cover">
      <img
        src="{{ site.xinxinming_meta.cover_image | relative_url }}"
        alt="{{ site.xinxinming_meta.cover_alt | default: 'Portada de Xin Xin Ming' }}"
        loading="eager"
        decoding="async"
      >
    </figure>
  {% endif %}
  <p>
    El contenido de esta sección forma parte del libro <em>Xin Xin Ming</em>. Aquí se presenta
    en formato web, reorganizado por versos, para facilitar su estudio y consulta.
  </p>
  <p>
    Cada página reúne un verso y su comentario correspondiente, manteniendo la continuidad del
    texto original publicado en el libro.
  </p>

  <p>
    <a class="pill is-filled" href="{{ '/xin-xin-ming/lectura/' | relative_url }}">Leer seguido</a>
    <a class="pill" href="{{ '/xin-xin-ming/versos/' | relative_url }}">Explorar versos</a>
    <a class="pill" href="{{ '/xin-xin-ming/apendices/' | relative_url }}">Apéndices</a>
    {% if site.xinxinming_meta.buy_url %}
      <a
        class="pill"
        href="{{ site.xinxinming_meta.buy_url }}"
        target="_blank"
        rel="sponsored nofollow noopener noreferrer"
      >{{ site.xinxinming_meta.buy_label | default: "Comprar en Amazon" }}</a>
    {% endif %}
  </p>

  {% assign versos = site.xinxinming_versos | sort: "verse_no" %}
  {% if versos.size > 0 %}
    <p class="post-meta">Versos disponibles: {{ versos.size }}</p>
    <div class="post-grid">
      {% for verso in versos limit: 6 %}
        <article class="post-card post-card--linked">
          <a class="post-card__link" href="{{ verso.url | relative_url }}">
            <h3>Verso {{ verso.verse_id }}</h3>
            <p>{{ verso.verse_text | truncate: 170 }}</p>
          </a>
        </article>
      {% endfor %}
    </div>
  {% endif %}
</section>
