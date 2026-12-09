<template>
    <div class="min-h-screen flex flex-col">
        <header class="bg-[var(--color-bg)] border-b-2 border-[var(--color-primary)]">
            <div class="mx-auto max-w-6xl px-6 pt-2 pb-3 flex flex-col items-center text-center">
                <NuxtLink to="/" class="block">
                    <img
                        src="/logo.png"
                        alt="Ersatz Festival"
                        class="block h-auto w-auto max-w-full max-h-48 sm:max-h-72 md:max-h-96 object-contain"
                    />
                </NuxtLink>
                <nav class="mt-2 flex flex-wrap justify-center gap-x-8 gap-y-2 text-sm sm:text-lg uppercase">
                    <NuxtLink
                        v-for="link in links"
                        :key="link.to"
                        :to="link.to"
                        class="text-[var(--color-ink)] hover:text-[var(--color-primary)]"
                        :class="{ '!text-[var(--color-primary)]': route.path === link.to }"
                    >
                        {{ link.name }}
                    </NuxtLink>
                </nav>
            </div>
        </header>

        <main class="flex-1">
            <slot />
        </main>

        <footer class="border-t-2 border-[var(--color-primary)] py-6 sm:py-8">
            <div
                class="mx-auto max-w-6xl px-6 flex flex-col sm:flex-row items-center justify-between gap-3 sm:gap-6 text-center sm:text-left text-base"
            >
                <div class="flex flex-col items-center sm:items-start gap-2">
                    <a
                        href="https://www.instagram.com/ersatz.festival"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="inline-flex items-center gap-2 text-[var(--color-ink)] hover:text-[var(--color-primary)]"
                    >
                        <Instagram class="w-5 h-5 fill-current" />
                        @ersatz.festival
                    </a>
                    <a
                        href="https://www.facebook.com/Ersatzfestival/"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="inline-flex items-center gap-2 text-[var(--color-ink)] hover:text-[var(--color-primary)]"
                    >
                        <Facebook class="w-5 h-5 fill-current" />
                        Ersatz Festival
                    </a>
                </div>
                <p class="text-xs uppercase tracking-widest text-[var(--color-muted)]">© {{ new Date().getFullYear() }} Ersatz Festival</p>
            </div>
        </footer>
    </div>
</template>

<script setup lang="ts">
import { useRoute } from 'vue-router';
import Instagram from '~/components/icons/Instagram.vue';
import Facebook from '~/components/icons/Facebook.vue';

const route = useRoute();

const links = [
    { name: 'Accueil', to: '/' },
    { name: 'Galerie', to: '/galerie' },
    { name: 'Historique', to: '/historique' },
];
</script>
