<script setup>
import { blogPage } from '~/utils/posts';

const props = defineProps({ number: { type: Number, required: true } });
const list = blogPage(props.number);
if (!list) throw createError({ statusCode: 404, statusMessage: 'Not found', fatal: true });
useHead({
  title: 'The Zone Report: training notes from Surgehall Athletic Club',
  meta: [
    { name: 'description', content: 'Notes from the Surgehall coaches on heart-rate training, strength blocks, Ride playlists, mobility and the first month on the floor.' },
  ],
});
</script>

<template>
<main id="main">
    <section class="page-hero dark">
      <span class="reg reg--tr" aria-hidden="true">+</span>
      <div class="wrap">
        <p class="kicker">The Zone Report</p>
        <h1>Notes from the <span class="slant">floor.</span></h1>
        <p class="lead">The Surgehall coaches write down what they teach: heart-rate training, strength blocks, playlists, mobility, and how to survive your first month. A new post every six weeks or so, on a Tuesday.</p>
      </div>
    </section>
    <div class="zonebar"></div>

    <section class="section" aria-label="Latest posts">
      <div class="wrap">
        <div class="posts">
          <template v-for="entry in list.posts" :key="entry.url">
            <article class="post-card">
              <a class="post-card__media" :href="entry.url" tabindex="-1"><img :src="entry.cover" :alt="entry.alt" width="800" height="500" loading="lazy"></a>
              <div class="post-card__body">
                <div class="meta"><span>Zone Report</span><span>{{ entry.date }}</span></div>
                <h2><a :href="entry.url">{{ entry.title }}</a></h2>
                <p>{{ entry.description }}</p>
                <p class="post-card__by">From the Surgehall coaches</p>
              </div>
            </article>
          </template>
        </div>

        <nav class="pagination" aria-label="Blog pages">
          <template v-if="list.prev"><a class="pagination__step" :href="list.prev">&larr; Newer</a></template>
          <template v-if="list.next"><a class="pagination__step" :href="list.next">Older &rarr;</a></template>
        </nav>
      </div>
    </section>
  </main>
</template>
