<script setup>
const site = useAppConfig();
const route = useRoute();
useHead({
  script: [
    site.chatsy_agent_id && { src: 'https://cdn.jsdelivr.net/npm/chatsy@latest/dist/chatsy.min.js', 'data-agent-id': site.chatsy_agent_id, 'data-button-background-color': '#ff3b30', 'data-button-text-color': '#000000', tagPosition: 'bodyClose' },
    site.slapform_form_id && { src: 'https://cdn.jsdelivr.net/npm/slapform@latest/dist/slapform.min.js', defer: true, tagPosition: 'bodyClose' },
  ].filter(Boolean),
});
</script>

<template>
<div>
<a class="skip-link" href="#main">Skip to content</a>

  <header class="site-header">
    <div class="wrap header-inner">
      <a class="logo" href="/" aria-label="Surgehall Athletic Club home">
        <svg viewBox="0 0 52 34" aria-hidden="true"><path class="logo-plate" d="M9 0h43l-9 34H0z"/><path class="logo-beat" d="M5 19h11l4-9 5 16 5-12 3 5h12"/></svg>
        <span>Surgehall</span>
      </a>
      <button class="nav-toggle" type="button" aria-expanded="false" aria-controls="site-nav" aria-label="Open menu"><span></span></button>
      <nav class="site-nav" id="site-nav" aria-label="Main">
        <ul>
          <li><a href="/" :aria-current="route.meta.slug === 'index' ? 'page' : null">Home</a></li>
          <li><a href="/#schedule">Schedule</a></li>
          <li><a href="/pricing/" :aria-current="route.meta.slug === 'pricing' ? 'page' : null">Pricing</a></li>
          <li><a href="/about/" :aria-current="route.meta.slug === 'about' ? 'page' : null">About</a></li>
          <li><a href="/blog/" :aria-current="route.meta.slug === 'blog' ? 'page' : null">Blog</a></li>
          <li><a href="/contact/" :aria-current="route.meta.slug === 'contact' ? 'page' : null">Contact</a></li>
        </ul>
      </nav>
      <div class="header-actions">
        <a class="btn btn--sm" href="/contact/">Free class</a>
      </div>
    </div>
  </header>
<slot />
<footer class="site-footer dark">
    <div class="wrap">
      <div class="footer-grid">
        <div>
          <a class="logo" href="/" aria-label="Surgehall Athletic Club home">
            <svg viewBox="0 0 52 34" aria-hidden="true"><path class="logo-plate" d="M9 0h43l-9 34H0z"/><path class="logo-beat" d="M5 19h11l4-9 5 16 5-12 3 5h12"/></svg>
            <span>Surgehall</span>
          </a>
          <p>A heart-rate coded training club in Denver's RiNo district. Five zones, one floor, no coasting.</p>
        </div>
        <div>
          <h2>Explore</h2>
          <ul><li><a href="/">Home</a></li><li><a href="/#schedule">Schedule</a></li><li><a href="/pricing/">Pricing</a></li><li><a href="/about/">About</a></li><li><a href="/blog/">Blog</a></li><li><a href="/contact/">Contact</a></li></ul>
        </div>
        <div>
          <h2>Classes</h2>
          <ul><li><a href="/#classes">Ignite</a></li><li><a href="/#classes">Iron</a></li><li><a href="/#classes">Ride</a></li><li><a href="/#classes">Row</a></li><li><a href="/#classes">Flow</a></li></ul>
        </div>
        <div>
          <h2>Visit</h2>
          <ul><li>1180 Foundry Lane</li><li>Denver, CO 80216</li><li><a href="tel:+17205550147">720 555 0147</a></li><li><a href="mailto:support@dreamrdesign.com">support@dreamrdesign.com</a></li></ul>
        </div>
      </div>
      <div class="legal"><span>&copy; {{ new Date().getFullYear() }} Surgehall Athletic Club</span><span>Train in every zone</span></div>
      <p class="theme-credit">Free theme by <a href="https://dreamrdesign.com" rel="noopener">Dreamr</a>. Built with <a href="https://chatsy.ai" rel="noopener">Chatsy AI chat</a> and <a href="https://slapform.com" rel="noopener">Slapform forms</a>.</p>
    </div>
    <div class="zonebar"></div>
  </footer>



</div>
</template>
