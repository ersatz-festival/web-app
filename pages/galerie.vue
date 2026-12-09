<template>
    <section class="mx-auto max-w-7xl px-4 sm:px-6 pt-10 pb-12">
        <h1 class="text-center text-3xl sm:text-5xl md:text-6xl text-[var(--color-primary)]">Les dernières éditions en photo &lt;3</h1>

        <div class="my-8 flex flex-wrap justify-center gap-3" role="group" aria-label="Filtrer les photos par année">
            <button
                v-for="year in filters"
                :key="year"
                type="button"
                :aria-pressed="selectedYear === year"
                class="cursor-pointer rounded-full border border-[var(--color-primary)] px-4 py-1 uppercase transition-colors"
                :class="
                    selectedYear === year
                        ? 'bg-[var(--color-primary)] text-[var(--color-bg)]'
                        : 'text-[var(--color-primary)] hover:bg-[var(--color-primary)] hover:text-[var(--color-bg)]'
                "
                @click="selectedYear = year"
            >
                {{ year === 'Toutes' ? 'Toutes' : year }}
            </button>
        </div>

        <div class="photo-grid">
            <button
                v-for="(photo, index) in filteredPhotos"
                :key="photo.file"
                type="button"
                class="photo-tile block w-full cursor-pointer focus-visible:outline-2 focus-visible:outline-offset-[-3px] focus-visible:outline-[var(--color-primary)]"
                :aria-label="`Voir la photo ${index + 1}, ${photo.year}, par ${photo.photographer}`"
                @click="openPhoto(index)"
            >
                <img
                    :src="`/galerie/miniatures/${photo.file}`"
                    :width="photo.width"
                    :height="photo.height"
                    alt=""
                    :loading="index < 4 ? 'eager' : 'lazy'"
                    decoding="async"
                    class="block h-auto w-full"
                />
            </button>
        </div>

        <dialog
            ref="dialog"
            class="lightbox"
            aria-label="Visionneuse de photos"
            @close="selectedIndex = null"
            @click.self="dialog?.close()"
            @keydown="onKeydown"
        >
            <template v-if="selectedPhoto">
                <button type="button" class="lightbox-close" aria-label="Fermer la visionneuse" autofocus @click="dialog?.close()">
                    ×
                </button>
                <button type="button" class="lightbox-previous" aria-label="Photo précédente" @click="movePhoto(-1)">‹</button>
                <figure class="lightbox-figure" @touchstart.passive="onTouchStart" @touchend.passive="onTouchEnd">
                    <img
                        :src="`/galerie/${selectedPhoto.file}`"
                        :alt="`Ersatz Festival ${selectedPhoto.year}, photo de ${selectedPhoto.photographer}`"
                    />
                    <figcaption aria-live="polite">
                        {{ selectedPhoto.year }} · Photo :
                        <a :href="selectedPhoto.instagram" target="_blank" rel="noopener noreferrer">{{ selectedPhoto.photographer }}</a>
                        <span class="sr-only"> (ouvre un nouvel onglet)</span>
                    </figcaption>
                </figure>
                <button type="button" class="lightbox-next" aria-label="Photo suivante" @click="movePhoto(1)">›</button>
            </template>
        </dialog>
    </section>
</template>

<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, shallowRef } from 'vue';
import { useHead } from '#imports';
import photos from '~/assets/data/galerie.json';

type YearFilter = 'Toutes' | number;

const filters: YearFilter[] = ['Toutes', ...new Set(photos.map((photo) => photo.year).sort((a, b) => b - a))];
const selectedYear = ref<YearFilter>('Toutes');
const shuffledPhotos = shallowRef(photos);
const filteredPhotos = computed(() =>
    shuffledPhotos.value.filter((photo) => selectedYear.value === 'Toutes' || photo.year === selectedYear.value)
);
const selectedIndex = ref<number | null>(null);
const selectedPhoto = computed(() => (selectedIndex.value === null ? null : filteredPhotos.value[selectedIndex.value]));
const dialog = ref<HTMLDialogElement | null>(null);

onMounted(() => {
    const shuffled = [...photos];
    for (let i = shuffled.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
    }
    shuffledPhotos.value = shuffled;
});

async function openPhoto(index: number) {
    selectedIndex.value = index;
    await nextTick();
    dialog.value?.showModal();
}

function movePhoto(direction: number) {
    if (selectedIndex.value === null) return;
    selectedIndex.value = (selectedIndex.value + direction + filteredPhotos.value.length) % filteredPhotos.value.length;
}

let touchStart: { x: number; y: number } | null = null;

function onTouchStart(event: TouchEvent) {
    const touch = event.changedTouches[0];
    touchStart = { x: touch.clientX, y: touch.clientY };
}

function onTouchEnd(event: TouchEvent) {
    if (!touchStart) return;
    const touch = event.changedTouches[0];
    const dx = touch.clientX - touchStart.x;
    const dy = touch.clientY - touchStart.y;
    touchStart = null;
    if (Math.abs(dx) > 50 && Math.abs(dx) > Math.abs(dy) * 1.5) movePhoto(dx > 0 ? -1 : 1);
}

function onKeydown(event: KeyboardEvent) {
    if (event.key === 'Escape') {
        event.preventDefault();
        dialog.value?.close();
    } else if (event.key === 'ArrowLeft' || event.key === 'ArrowRight') {
        event.preventDefault();
        movePhoto(event.key === 'ArrowLeft' ? -1 : 1);
    }
}

onBeforeUnmount(() => dialog.value?.close());

useHead({
    title: 'Galerie | Ersatz Festival',
    meta: [
        { name: 'description', content: 'Retour en images sur les éditions du Ersatz Festival.' },
        { property: 'og:title', content: 'Galerie | Ersatz Festival' },
        { property: 'og:description', content: 'Retour en images sur les éditions du Ersatz Festival.' },
        { property: 'og:image', content: 'https://ersatzfestival.ch/logo.png' },
        { property: 'og:url', content: 'https://ersatzfestival.ch/galerie' },
    ],
    link: [{ rel: 'canonical', href: 'https://ersatzfestival.ch/galerie' }],
});
</script>

<style scoped>
.photo-grid {
    columns: 2;
    column-gap: 0;
}

.photo-tile {
    break-inside: avoid;
}

@media (min-width: 640px) {
    .photo-grid {
        columns: 3;
    }
}

@media (min-width: 1024px) {
    .photo-grid {
        columns: 4;
    }
}

.lightbox {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    max-width: none;
    max-height: none;
    margin: 0;
    padding: 3.5rem 3rem 1rem;
    background: rgb(0 0 0 / 94%);
    color: white;
}

.lightbox::backdrop {
    background: rgb(0 0 0 / 94%);
}

.lightbox[open] {
    display: flex;
    align-items: center;
    justify-content: center;
}

.lightbox-figure {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    width: 100%;
    height: 100%;
    min-width: 0;
}

.lightbox-figure img {
    max-width: 100%;
    max-height: calc(100% - 3rem);
    object-fit: contain;
}

.lightbox-figure figcaption {
    padding-top: 0.75rem;
    text-align: center;
    font-size: 0.875rem;
}

.lightbox-figure a {
    text-decoration: underline;
}

.lightbox-close,
.lightbox-previous,
.lightbox-next {
    position: absolute;
    display: grid;
    width: 3rem;
    height: 3rem;
    place-items: center;
    cursor: pointer;
    font-size: 2.5rem;
    line-height: 1;
}

.lightbox-close {
    top: 0.5rem;
    right: 0.5rem;
}

.lightbox-previous {
    top: 50%;
    left: 0;
    transform: translateY(-50%);
}

.lightbox-next {
    top: 50%;
    right: 0;
    transform: translateY(-50%);
}

@media (max-width: 639px) {
    .lightbox {
        padding: 0 0 1rem;
    }

    .lightbox-previous,
    .lightbox-next {
        bottom: 0.5rem;
        transform: none;
        top: auto;
    }

    .lightbox-previous {
        left: 0.5rem;
    }

    .lightbox-next {
        right: 0.5rem;
        left: auto;
    }
}
</style>
