---
layout: default
title: Settings
permalink: /settings/
---

<div class="settings-page">

  <div class="settings-heading">
    <div>
      <h1>Settings</h1>
      <p>Technical information and site configuration.</p>
    </div>
    <span class="settings-icon">⚙</span>
  </div>

  <section class="settings-counter">
    <div class="settings-section-title">
      <span>◉</span>
      <h2>Visitor Counter</h2>
    </div>
    <div class="counter-number" id="visitor-count">
      <!-- Cloudflare Web Analytics -->
      <p><span id="contador-vhtforge">Cargando...</span></p>
      <!-- End Cloudflare Web Analytics -->
    </div>
    <p>Total visits across my websites.</p>
    <small>A little piece of the internet, visited from everywhere.</small>
  </section>

  <div class="settings-grid">

    <section class="settings-card">
      <h2>ⓘ Site Information</h2>
      <dl>
        <dt>Name</dt>
        <dd>The Underworld</dd>
        <dt>Author</dt>
        <dd>Alicia</dd>
        <dt>Description</dt>
        <dd>A personal archive of technology, discoveries and things worth keeping.</dd>
      </dl>
    </section>

    <section class="settings-card">
      <h2>⌘ Platform</h2>
      <dl>
        <dt>Hosting</dt>
        <dd>GitHub Pages</dd>
        <dt>Generator</dt>
        <dd>Jekyll</dd>
        <dt>Content format</dt>
        <dd>Markdown</dd>
        <dt>Repository</dt>
        <dd><a href="https://github.com/vhtforge/blogspot" target="_blank" rel="noopener noreferrer">vhtforge/blogspot ↗</a></dd>
      </dl>
    </section>

    <section class="settings-card">
      <h2>▤ Content Structure</h2>
      <dl>
        <dt>Categories</dt>
        <dd>Categories are dynamically retrieved from the category field in each post's Front Matter. Posts are organized in category folders at the repository root.</dd>
        <dt>Tags</dt>
        <dd>Manually assigned to each publication</dd>
        <dt>Archives</dt>
        <dd>Organized by publication date</dd>
        <dt>Comments</dt>
        <dd>Via GitHub Discussions: The Coven Lounge</dd>
        <dt>Modification Guidelines</dt>
        <dd>Before making any changes to the site, consult: [View the Post Elements Reference →](https://vhtforge.github.io/blogspot/kb/post-elements-code-reference/)
        {% include post-elements/download.html
         file="kb/post-elements-code-reference/index.md"
         name="Code Reference"%}
         </dd>
      </dl>
    </section>

    <section class="settings-card">
      <h2>⛨ Privacy</h2>
      <p>This is a public, static website. No user accounts or login are required.</p>
      <p class="settings-note">VISITOR STATISTICS:</p>
      <p>
        Blogspot:  <strong><span id="contador-vhtforge-blogspot">Cargando...</span></strong><br>
        CV:  <strong><span id="contador-vhtforge-cv">Cargando...</span></strong><br>      
        Digital Vault:  <strong><span id="contador-vhtforge-dv">Cargando...</span></strong><br>
        Fotolog:  <strong><span id="contador-vhtforge-fotolog">Cargando...</span></strong><br>
        Portfolio:  <strong><span id="contador-vhtforge-portfolio">Cargando...</span></strong>
      </p>

    </section>

  </div>

  <div class="settings-footer">
    VHTForge · Technical Information
  </div>

</div>



<!-- Cloudflare KV: Global visitor tracking (Read only script for two or more sites: GET) -->
<script>
  document.addEventListener("DOMContentLoaded", () => {
    const sitios = [
      { 
        nombre: "vhtforge", 
        url: "https://visitas.vhtforge.workers.dev/?site=vhtforge",
        idElemento: "contador-vhtforge"
      },
      { 
        nombre: "vhtforge-fotolog", 
        url: "https://visitas.vhtforge.workers.dev/?site=vhtforge-cv",
        idElemento: "contador-vhtforge-cv"
      },
      { 
        nombre: "vhtforge-fotolog", 
        url: "https://visitas.vhtforge.workers.dev/?site=vhtforge-fotolog",
        idElemento: "contador-vhtforge-fotolog"
      },
      { 
        nombre: "vhtforge-blogspot", 
        url: "https://visitas.vhtforge.workers.dev/?site=vhtforge-blogspot",
        idElemento: "contador-vhtforge-blogspot"
      },
      { 
        nombre: "vhtforge-fotolog", 
        url: "https://visitas.vhtforge.workers.dev/?site=vhtforge-portfolio",
        idElemento: "contador-vhtforge-portfolio"
      },
      { 
        nombre: "vhtforge-fotolog", 
        url: "https://visitas.vhtforge.workers.dev/?site=vhtforge-dv",
        idElemento: "contador-vhtforge-dv"
      }
    ];
    sitios.forEach(sitio => {
      fetch(sitio.url)
        .then(res => {
          if (!res.ok) throw new Error(`Código ${res.status}`);
          return res.json();
        })
        .then(datos => {
          const elemento = document.getElementById(sitio.idElemento);
          if (elemento) {
            elemento.textContent = datos.views;
          }
        })
        .catch(err => {
          console.error(`Error al leer visitas de ${sitio.nombre}:`, err);
          const elemento = document.getElementById(sitio.idElemento);
          if (elemento) elemento.textContent = "--";
        });
    });
  });
</script>

