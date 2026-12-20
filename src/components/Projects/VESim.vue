<script setup>
import Carousel from '../Carousel.vue';
import Window from './../Window.vue';

import img1 from '../../assets/projects/01_map_select.png';
import img2 from '../../assets/projects/03_charger_sim.png';
import img3 from '../../assets/projects/07_sim_results.png';
import img4 from '../../assets/projects/10_anal_map.png';

const props = defineProps(['id']);
const slides = [
    {
        src: img1,
        alt: '',
        legend: 'Fig1 - A PTD selection map for analysis'
    },
    {
        src: img2,
        alt: '',
        legend: 'Fig2 - Simulation of load after charger installation'
    },
    {
        src: img3,
        alt: '',
        legend: 'Fig3 - Results of a monte carlo simulation of modernisation of public lighting and charger installation'
    },
    {
        src: img4,
        alt: '',
        legend: 'Fig4 - Result of a regional statistical analysis, showing the most suitable regions for charger installation'
    }
];

</script>

<template>
    <Window
        :id="props.id"
        title="EV charger load predictor"
        :resizeable="true"
        :closeable="true"
        :size="{ width: 500, height: undefined }"
    >

    <h4>EV charger installation predictor in the Portuguese grid</h4>
    <p>A university data analysis project, built in a team of three, predicts how much capacity the Portuguese electrical grid has for EV chargers. 
        It uses open data from <a href="https://www.e-redes.pt/pt-pt">e-REDES</a> and tries to assess how efficiency would improve if public lighting started using LEDs. </p>
    <p> The final application is a training pipeline, a FastAPI backend that serves the models for predictions and simulations, 
        and a Vue frontend to explore them and compare the impact of EV charger installation</p>
    
    <div class="status-bar">
        <p class="status-bar-field">Made using: Python, FastAPI, Vue</p>
        <p class="status-bar-field">Status: <span class="good">Finished</span></p>
        <p class="status-bar-field">Source: <a href="https://github.com/librerui/anadi-project">Github</a></p>
    </div>

    <br>

    <Carousel width="400" :slides="slides" />

    </Window>
</template>

<style scoped>

.full-image {
    width: 400px;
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
    margin-top: 8px;
}

</style>