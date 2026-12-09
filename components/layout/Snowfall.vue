<template>
    <canvas ref="canvas" class="fixed inset-0 z-40 h-full w-full pointer-events-none" aria-hidden="true"></canvas>
</template>

<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue';

interface Flake {
    x: number;
    y: number;
    size: number;
    lines: number;
    angle: number;
    spin: number;
    speed: number;
    drift: number;
    phase: number;
}

const canvas = ref<HTMLCanvasElement | null>(null);
const COLOR = '#f37420';
const COUNT = 45;
const BRANCHES = [3, 4, 5];

let ctx: CanvasRenderingContext2D | null = null;
let flakes: Flake[] = [];
let width = 0;
let height = 0;
let frame = 0;
let last = 0;

function createFlake(randomY: boolean): Flake {
    return {
        x: Math.random() * width,
        y: randomY ? Math.random() * height : -20,
        size: 4 + Math.random() * 5,
        lines: BRANCHES[Math.floor(Math.random() * BRANCHES.length)],
        angle: Math.random() * Math.PI,
        spin: (Math.random() - 0.5) * 0.8,
        speed: 25 + Math.random() * 35,
        drift: 8 + Math.random() * 14,
        phase: Math.random() * Math.PI * 2,
    };
}

function resize() {
    const el = canvas.value;
    if (!el || !ctx) return;
    const dpr = window.devicePixelRatio || 1;
    width = window.innerWidth;
    height = window.innerHeight;
    el.width = width * dpr;
    el.height = height * dpr;
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
}

function draw(flake: Flake) {
    if (!ctx) return;
    ctx.save();
    ctx.translate(flake.x, flake.y);
    ctx.rotate(flake.angle);
    ctx.beginPath();
    for (let i = 0; i < flake.lines; i++) {
        const a = (i * Math.PI) / flake.lines;
        ctx.moveTo(-Math.cos(a) * flake.size, -Math.sin(a) * flake.size);
        ctx.lineTo(Math.cos(a) * flake.size, Math.sin(a) * flake.size);
    }
    ctx.stroke();
    ctx.restore();
}

function tick(now: number) {
    if (!ctx) return;
    const dt = Math.min((now - last) / 1000, 0.05);
    last = now;
    ctx.clearRect(0, 0, width, height);
    ctx.strokeStyle = COLOR;
    ctx.lineWidth = 1.5;
    ctx.lineCap = 'round';
    flakes.forEach((flake, i) => {
        flake.y += flake.speed * dt;
        flake.phase += dt;
        flake.x += Math.sin(flake.phase) * flake.drift * dt;
        flake.angle += flake.spin * dt;
        if (flake.y > height + 20) flakes[i] = createFlake(false);
        draw(flakes[i]);
    });
    frame = requestAnimationFrame(tick);
}

onMounted(() => {
    if (!canvas.value || window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
    ctx = canvas.value.getContext('2d');
    resize();
    flakes = Array.from({ length: COUNT }, () => createFlake(true));
    window.addEventListener('resize', resize);
    last = performance.now();
    frame = requestAnimationFrame(tick);
});

onBeforeUnmount(() => {
    cancelAnimationFrame(frame);
    window.removeEventListener('resize', resize);
});
</script>
