<script setup>
import Window from './../Window.vue';

const props = defineProps(['id']);
</script>

<template>
    <Window
        :id="props.id"
        title="Shodrone"
        :resizeable="true"
        :closeable="true"
        :size="{ width: 500, height: undefined }"
    >

    <h4>Shodrone service</h4>
    <p>A back-office for a fictional drone company to manage drone multimedia displays, client exclusivity contracts and proprietary figure collections. I worked on the 
        Java back-office and database, the DSL, but mostly the C simulation server and the show rendering and collision detection.</p>
    <p>Flight routines are written in a custom DSL with move and rotate commands per drone. It's parsed with ANTLR in a plugin architecture, so external scripts can be 
        loaded dynamically.</p>
    <p>The simulation server is written in C and called over HTTP by the back-office. It takes the drone instructions and simulates translations and rotations using quaternion math. 
        The hardest part was fast drones passing through each other between frames, which I solved with swept collision detection using AABBs. The results are rendered 
        by my own 3D renderer so the company can visualise the figures they create.</p>
    <div class="status-bar">
        <p class="status-bar-field">Made using: Java, C, ANTLR, MySQL</p>
        <p class="status-bar-field">Status: <span class="good">Finished</span></p>
    </div>

    <br>

    <img class="full-image bevel" src="../../assets/projects/shodrone.gif" alt="a line of boxes representing drones move and rotate">
    <p class="legend">Fig1 - The rendered output of a figure using drone flight instruction</p>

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