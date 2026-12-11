<script setup lang="ts">
import { computed, watchEffect } from 'vue';
import { RouterView, useRoute } from 'vue-router';
import PortfolioLayout from '@/layouts/PortfolioLayout.vue';
import { portfolioData } from '@/data/portfolio';

const route = useRoute();
const sections = computed(() => route.meta.sections);

watchEffect(() => {
    document.title = route.meta.title;

    const description = document.querySelector<HTMLMetaElement>('meta[name="description"]');
    if (description) {
        description.content = route.meta.description;
    } else {
        console.error('[SEO] The page description tag is missing.');
    }

    let canonical = document.querySelector<HTMLLinkElement>('link[rel="canonical"]');
    if (!canonical) {
        canonical = document.createElement('link');
        canonical.rel = 'canonical';
        document.head.appendChild(canonical);
    }
    canonical.href = new URL(route.path, portfolioData.personal.website).href;
    console.info(`[SEO] Updated metadata for "${route.path}".`);
});
</script>

<template>
    <PortfolioLayout :key="route.fullPath" :sections="sections">
        <RouterView />
    </PortfolioLayout>
</template>
