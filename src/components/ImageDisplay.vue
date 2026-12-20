<script setup>
import Window from './Window.vue';

const props = defineProps(['id', 'url', 'width', 'height', 'title']); 

const url = props.url || 'img/missing.png';
const width = Math.min(props.width || 20, window.innerWidth * 0.9 - 64);

</script>

<template>
    <Window
        :id="props.id"
        title="Image Renderer"
        :resizeable="true"
        :closeable="true"
        :size="{ width: undefined, height: undefined }"
    >
    <div>
        <img class="bevel" :src="url" :alt="title" :style="{ width: `${width}px`, maxHeight: '75vh', objectFit: 'contain' }" />
        <p class="center">{{ title }}</p>
    </div>
    </Window>
</template>