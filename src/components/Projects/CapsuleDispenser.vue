<script setup>
import Window from './../Window.vue';
import Carousel from '../Carousel.vue';

import img1 from '../../assets/projects/cslab1.png';
import img2 from '../../assets/projects/cslab2.png';
import img3 from '../../assets/projects/cslab3.png';

const props = defineProps(['id']);

// Replace the files, alt texts and legends with your own
const slides = [
    {
        src: img1,
        alt: 'The capsule dispensing machine',
        legend: 'Fig1 - The dispenser'
    },
    {
        src: img2,
        alt: 'The dashboard showing the dispenser data',
        legend: 'Fig2 - The dashboard'
    },
    {
        src: img3,
        alt: 'A SystemView timeline of the main controller tasks running on both cores',
        legend: 'Fig3 - Task scheduling on both cores of the ESP32-S3 captured with SystemView'
    }
];
</script>

<template>
    <Window
        :id="props.id"
        title="Smart Coffee Capsule Dispenser"
        :resizeable="true"
        :closeable="true"
        :size="{ width: 500, height: undefined }"
    >

    <h4>Smart Coffee Capsule Dispenser</h4>
    <p>A coffee capsule dispensing machine with NFC logins. The are two ESP-IDF projects that run FreeRTOS:
        a main controller on an ESP32-S3, and a module controller on an ESP32-C3, one per capsule flavor.</p>

    <p>The main controller handles user input, talks to the server and the MQTT broker, and coordinates the modules. 
        When someone picks a capsule, it checks the session, the budget
        and the stock, then sends a dispense command over BLE to the module. 
        The module drives the servo and verifies the result with an IR sensor and a weight check.</p>
    <p>The rest of the system is a C++ server for authentication and data keeping, a shared C++ library, an MQTT component and a Vue dashboard.</p>

    <div class="status-bar">
        <p class="status-bar-field">Made using: C, C++, ESP-IDF, FreeRTOS, BLE, MQTT, Vue</p>
        <p class="status-bar-field">Status: <span class="wip">In progress</span></p>
    </div>

    <br>

    <Carousel width="400" :slides="slides" />

    </Window>
</template>

<style scoped>

.wip {
    color: #b36b00;
}

</style>