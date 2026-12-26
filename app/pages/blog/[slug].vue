<script setup>
import { blogEntry } from '~/utils/posts';

definePageMeta({ slug: 'blog-post' });
const entry = blogEntry(useRoute().params.slug);
if (!entry) throw createError({ statusCode: 404, statusMessage: 'Not found', fatal: true });
useHead({
  title: entry.title,
  meta: [
    { name: 'description', content: entry.description },
  ],
});
</script>

<template>
<main id="main">
    <article class="post">
      <header class="page-hero post-head dark">
        <span class="reg reg--tr" aria-hidden="true">+</span>
        <div class="wrap">
          <p class="kicker">The Zone Report</p>
          <h1>{{ entry.title }}</h1>
          <p class="post-meta"><span>From the Surgehall coaches</span><span>{{ entry.date }}</span></p>
        </div>
      </header>
      <div class="zonebar"></div>

      <div class="wrap post-wrap">
        <figure class="post-lead">
          <img :src="entry.cover" :alt="entry.alt" width="800" height="500">
        </figure>

        <div class="post-body" v-html="entry.content"></div>

        <a class="post-back" href="/blog/"><span class="arr" aria-hidden="true">&larr;</span> Back to The Zone Report</a>
      </div>
    </article>
  </main>
</template>
