<script setup>
import { ref } from 'vue';
import Window from './Window.vue';

const props = defineProps(['id']);    
const tab = ref('pl');

</script>

<template>
    <Window
        :id="props.id"
        title="Technical Qualifications"
        :resizeable="true"
        :closeable="true"
        :size="{ width: 550, height: undefined }"
    >
    <div class="window-body">      
        <menu role="tablist">
            <li @click="tab = 'pl'" role="tab" :aria-selected="tab == 'pl'"><a href="#tabs">Languages</a></li>
            <li @click="tab = 'em'" role="tab" :aria-selected="tab == 'em'"><a href="#tabs">Embedded &amp; low level</a></li>
            <li @click="tab = 'gd'" role="tab" :aria-selected="tab == 'gd'"><a href="#tabs">Game development</a></li>
            <li @click="tab = 'tl'" role="tab" :aria-selected="tab == 'tl'"><a href="#tabs">Tools &amp; libraries</a></li>
        </menu>
        <div class="window" role="tabpanel">

          <div v-if="tab == 'pl'" class="window-body">

            <div class="columns group-container">

                <div>

                    <div class="group">
                        <div class="icon-group">
                            <p>C / C++</p>
                            <img src="../assets/c.png" alt="C++ icon">
                        </div>
                    </div>

                    <div class="group">
                        <div class="icon-group">
                            <p>Python</p>
                            <img src="../assets/python.png" alt="Python icon">
                        </div>
                    </div>
        
                    <div class="group">
                        <div class="icon-group">
                            <p>Java</p>
                            <img src="../assets/java.png" alt="Java icon">
                        </div>
                    </div>
        
                    <div class="group">
                        <div class="icon-group">
                            <p>C#</p>
                            <img src="../assets/csharp.png" alt="C# icon">
                        </div>
                    </div>
        
                    <div class="group">
                        <div class="icon-group">
                            <p>JavaScript</p>
                            <img src="../assets/js.png" alt="JavaScript icon">
                        </div>
                    </div>
        
                </div>
                
                <hr>
                    
                <div class="pad-me">

                    <p>
                        Some other languages I've learned but don't have enough experience to confidently list here are:                    
                    </p>

                        <ul>
                            <li>PHP</li>
                            <li>Assembly x86</li>
                            <li>Pascal</li>
                            <li>VBA</li>
                            <li>GLSL</li>
                            <li>Prolog</li>
                        </ul>
                </div>
            </div>

          </div>

          <div v-else-if="tab == 'em'" class="window-body">

            <div class="board-row">

                <div class="board">
                    <img src="../assets/esp32.png" alt="ESP32 board icon">
                    <p>ESP32</p>
                </div>

                <div class="board">
                    <img src="../assets/raspberrypi.png" alt="Raspberry Pi board icon">
                    <p>Raspberry Pi</p>
                </div>

                <div class="board">
                    <img src="../assets/arduino.png" alt="Arduino board icon">
                    <p>Arduino</p>
                </div>

            </div>

            <hr>

            <div class="pad-me emb-grid emb-grid-3">

                <div>
                  <p><b>RTOS and firmware</b></p>
                  <ul>
                    <li>FreeRTOS</li>
                    <li>ESP-IDF</li>
                    <li>Zephyr</li>
                    <li>MicroPython</li>
                  </ul>
                </div>
              
                <div>
                  <p><b>Peripherals</b></p>
                  <ul>
                    <li>SPI</li>
                    <li>PWM</li>
                    <li>GPIO</li>
                    <li>CAN</li>
                  </ul>
                </div>
              
                <div>
                  <p><b>Protocols</b></p>
                  <ul>
                    <li>Wi-Fi</li>
                    <li>BLE</li>
                    <li>MQTT</li>
                  </ul>
                </div>
              
              </div>
          </div>

          <div v-else-if="tab == 'gd'" class="window-body">
            
            <div class="game-group-container">

                <div class="game-group">
                    <div class="game-icon-group ">
                        <p>Raylib</p>
                        <img src="../assets/raylib.png" alt="Raylib icon">
                    </div>
                </div>

                <div class="game-group">
                    <div class="game-icon-group ">
                        <p>Unity</p>
                        <img src="../assets/unity.png" alt="Unity icon">
                    </div>
                </div>

                <div class="game-group">
                    <div class="game-icon-group ">
                        <p>GameMaker Studio</p>
                        <img src="../assets/gamemaker.webp" alt="Gamemaker">
                    </div>
                </div>

                <div class="game-group">
                    <div class="game-icon-group ">
                        <p>LibGDX</p>
                        <img src="../assets/lib-gdx.png" alt="LibGDX icon">
                    </div>
                </div>
            </div>

          </div>

          <div v-else-if="tab == 'tl'" class="window-body">
            <div class="pad-me emb-grid">
          
              <div>
                <p><b>C++ libraries</b></p>
                <ul>
                  <li>SDL 2</li>
                  <li>OpenGL</li>
                  <li>Crow</li>
                  <li>Detours</li>
                </ul>

                <p><b>Java libraries</b></p>
                <ul>
                  <li>Swing &amp; JavaFX</li>
                  <li>LWJGL</li>
                  <li>JUnit</li>
                  <li>JDBC</li>
                </ul>

                <p><b>Python libraries</b></p>
                <ul>
                  <li>Pandas</li>
                  <li>SciPy</li>
                  <li>BeautifulSoup</li>
                  <li>PIL</li>
                </ul>
              </div>
          
              <div>
                <p><b>Testing &amp; analysis</b></p>
                <ul>
                  <li>GoogleTest</li>
                  <li>Valgrind</li>
                  <li>clang-tidy</li>
                </ul>

                <p><b>Toolchain</b></p>
                <ul>
                  <li>GCC, Clang</li>
                  <li>Make &amp; CMake</li>
                  <li>Git</li>
                </ul>
          
                <p><b>Documentation</b></p>
                <ul>
                    <li>Doxygen</li>
                    <li>PlantUML</li>
                    <li>GnuPlot</li>
                </ul>
              </div>
          
            </div>
          </div>
        </div>
      </div>

    </Window>
</template>

<style scoped>

.group {
    display: flex;
    align-items: center;
    justify-content: center;
}

.icon-group {
    display: flex;
    align-items: center;
    justify-content: center;
}

.icon-group img {
    width: 20px;
    height: auto;
    margin: 0 10px;

    margin-top: auto;
    margin-bottom: auto;

    image-rendering: pixelated;
}

.icon-group p {

    font-weight: bold;
    font-size: 1.2em;
}

.group-container {

    margin-left: 20px;
    margin-right: 20px;
}

.pad-me {
    
    padding: 0 20px 0px 20px;
    margin: auto;

    width: 100%;
}

.game-group-container {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;

    gap: 20px;

    margin-top: 20px;
    margin-bottom: 20px;
}

.game-group {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100%;
}

.game-group p {
    font-weight: bold;
    font-size: 1.2em;
    padding: 10px;
    padding-bottom: 0;
    margin: 0;
}

.game-group img {
    width: 80px;
    height: auto;
    display: block;
    margin: auto;

    image-rendering: pixelated;
}

.emb-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0 24px;
}

.emb-grid ul {
    margin-top: 4px;
    padding-left: 20px;
}

.emb-grid-3 {
    grid-template-columns: repeat(3, 1fr);
    gap: 0 16px;
}

.board-row {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    align-items: flex-end;

    gap: 28px;

    margin-top: 20px;
    margin-bottom: 8px;
}

.board {
    display: flex;
    flex-direction: column;
    align-items: center;
}

.board img {
    width: 64px;
    height: 64px;
    display: block;

    image-rendering: pixelated;
}

.board p {
    font-weight: bold;
    font-size: 1.1em;
    margin: 6px 0 0 0;
}

</style>