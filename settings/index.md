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
    <div class="counter-number" id="visitor-count">—+</div>
    <p>Total visits across my websites.</p>
    <small>A little piece of the internet, visited from everywhere.</small>

    <!-- Cloudflare Web Analytics -->
    <!-- 1. El lugar visible donde aparecerá el número -->
    <p>Visitas: <span id="contador-visitas">Cargando...</span></p>
    <!-- 2. El script que conecta con tu paquete de GitHub -->
    <script type="module">
      import { registrarVisita } from 'https://jsdelivr.net/gh/vhtforge/toolbox@main/packages/visit-counter/index.js';
      registrarVisita().then(data => {
        if (data && data.views !== undefined) {
          document.getElementById('contador-visitas').textContent = data.views;
        }
      });
    </script>
    <!-- End Cloudflare Web Analytics -->
    
  </section>

  <div class="settings-grid">

    <section class="settings-card">
      <h2>◎ Site Information</h2>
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
        <dd>DEV · STACK · SECURITY · KB · TROUBLESHOOTING · BDR · VAULT</dd>
        <dt>Tags</dt>
        <dd>Manually assigned to each publication</dd>
        <dt>Archives</dt>
        <dd>Organized by publication date</dd>
        <dt>Comments</dt>
        <dd>Via GitHub Discussions: The Coven Lounge</dd>
      </dl>
    </section>

    <section class="settings-card">
      <h2>♧ Privacy</h2>
      <p>This is a public, static website. No user accounts or login are required.</p>
      <p class="settings-note">Visitor statistics will be displayed here once the counter is configured.</p>
    </section>

  </div>

  <div class="settings-footer">
    The Underworld · Technical Information
  </div>

</div>
