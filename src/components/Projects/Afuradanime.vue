<script setup>
import Window from './../Window.vue';

import img1 from '../../assets/projects/afurada.png';
import img2 from '../../assets/projects/trigun.png';
import img3 from '../../assets/projects/groups.png';
import Carousel from '../Carousel.vue';

const props = defineProps(['id']);

const slides = [
    {
        src: img1,
        alt: '',
        legend: 'Fig1 - Explore anime page'
    },
    {
        src: img2,
        alt: '',
        legend: 'Fig2 - Trigun anime with details'
    },
    {
        src: img3,
        alt: '',
        legend: 'Fig3 - Groups page where users discuss and share recommendations'
    }
];

</script>

<template>
    <Window
        :id="props.id"
        title="Shodrone"
        :resizeable="true"
        :closeable="true"
        :size="{ width: 500, height: undefined }"
    >

    <h4>Afuradanime</h4>
    <p>A personal project of a friend that combines a social network, an anime database and tracker, and a community site. 
        I worked mostly on tooling and the backend. The backend is written in Go with PostgreSQL and handles authentication, profiles, the social features (lists, friends, 
        reviews), and serves the anime dataset and search through an API which is synced with a custom syncer tool, it pulls open data from 
        MyAnimeList into a local SQLite file, it runs monthly, with a daily partial sync that adds new entries and updates airing anime</p>
    <div class="status-bar">
        <p class="status-bar-field">Made using: Go, PostgreSQL, SQLite</p>
        <p class="status-bar-field">Status: <span class="wip">In progress</span></p>
        <p class="status-bar-field">Source: <a href="https://github.com/afuradanime">Github</a></p>
    </div>


    <br>

    <Carousel width="400" :slides="slides" />


    </Window>
</template>

<style scoped>

.full-image {
    width: 320px;
    height: auto;

    display: block;
    margin-left: auto;
    margin-right: auto;
}

.good {
    color: green;
}

.legend {

    text-align: center;
    font-style: italic;
}

</style>