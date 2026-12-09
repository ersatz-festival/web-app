<template>
    <NuxtLayout>
        <NuxtPage />
    </NuxtLayout>
    <ClientOnly>
        <Snowfall />
    </ClientOnly>
</template>

<script setup lang="ts">
import Snowfall from '~/components/layout/Snowfall.vue';
</script>
