<template>
    <section class="mx-auto max-w-3xl px-6 py-16 sm:py-24 text-center">
        <p class="mb-4 text-lg sm:text-2xl text-[var(--color-primary)]">On revient bientôt !!</p>
        <p class="whitespace-nowrap text-[min(7.5vw,6rem)] uppercase leading-none text-[var(--color-primary)]">20 – 22 août 2027</p>
        <p class="mt-6 text-lg sm:text-2xl text-[var(--color-primary)]">St-Blaise, Le Clos-aux-Moines &lt;3</p>

        <dl class="mt-16 grid gap-8 sm:grid-cols-3 text-base sm:text-lg">
            <div v-for="contact in contacts" :key="contact.email">
                <dt class="text-xs uppercase tracking-widest text-[var(--color-primary)] mb-1">{{ contact.label }}</dt>
                <dd>
                    <a :href="`mailto:${contact.email}`" class="text-[var(--color-ink)] hover:text-[var(--color-primary)]">
                        {{ contact.email }}
                    </a>
                </dd>
            </div>
        </dl>
    </section>
</template>

<script setup lang="ts">
import { useHead } from '#imports';

const contacts = [
    { label: 'Billetterie', email: 'billetterie@ersatzfestival.ch' },
    { label: 'Infos', email: 'info@ersatzfestival.ch' },
    { label: 'Programmation', email: 'prog@ersatzfestival.ch' },
];

useHead({
    title: 'Ersatz Festival | 20-22 août 2027',
    meta: [
        { name: 'description', content: 'Ersatz Festival, du 20 au 22 août 2027 à St-Blaise.' },
        { property: 'og:title', content: 'Ersatz Festival | 20-22 août 2027' },
        { property: 'og:description', content: 'Ersatz Festival, du 20 au 22 août 2027 à St-Blaise.' },
        { property: 'og:image', content: 'https://ersatzfestival.ch/logo.png' },
        { property: 'og:url', content: 'https://ersatzfestival.ch/' },
        { property: 'og:type', content: 'website' },
    ],
});
</script>
