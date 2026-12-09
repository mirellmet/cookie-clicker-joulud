<script setup>
import { ref } from 'vue';
import BuildingButton from '../components/BuildingButton.vue';
import Snowflakes from '../components/Snowflakes.vue';

let cookies = ref(0);
let cps = ref(0);

setInterval(() => {
    cookies.value += cps.value;
}, 1000);

let buildings = ref([
    {name: 'Kuum kakao', icon: '☕', cps: 0.1, price: 15, count: 0},
    {name: 'Päkapikk', icon: '🧝', cps: 1, price: 100, count: 0},
    {name: 'Jõuluvana', icon: '🎅', cps: 10, price: 1000, count: 0},
]);

// Iga klõpsu peale kukub piparkoogi kohalt alla üks lumehelves
let fallingFlakes = ref([]);
let flakeId = 0;

function clickCookie() {
    cookies.value++;
    const flake = {
        id: flakeId++,
        x: 20 + Math.random() * 60,       // kus kohas piparkoogi kohal helves tekib (%)
        spin: Math.random() > 0.5 ? 1 : -1,
    };
    fallingFlakes.value.push(flake);
    setTimeout(() => {
        fallingFlakes.value = fallingFlakes.value.filter(f => f.id !== flake.id);
    }, 1200);
}

function buyBuilding(building) {
    if(cookies.value >= building.price) {
        cookies.value -= building.price;
        cps.value += building.cps;
        building.count++;
    }
}

// Tulede värvid vanikus
const lightColors = ['#ff4d4d', '#ffd23f', '#3bceac', '#4d9bff'];
</script>

<template>
    <div class="columns">
        <div class="column xmas-left has-text-centered">
            <h1>{{ parseFloat(cookies.toFixed(1)) }} piparkooki! 🎄</h1>
            <h3>sekundis {{ parseFloat(cps.toFixed(1)) }}</h3>
            <div class="cookie-area" @click="clickCookie">
                <span class="cookie">🍪</span>
                <span
                    v-for="flake in fallingFlakes"
                    :key="flake.id"
                    class="click-flake"
                    :style="{ left: flake.x + '%', '--spin': flake.spin }"
                >❄</span>
            </div>
        </div>
        <div class="column xmas-middle has-text-centered">
          <Snowflakes />
          <div class="lights">
            <span
              v-for="n in 14"
              :key="n"
              class="bulb"
              :style="{ backgroundColor: lightColors[n % lightColors.length], animationDelay: (n % 3) * 0.4 + 's' }"
            ></span>
          </div>
          <p class="greeting">Häid jõule!</p>
        </div>

        <div class="column xmas-right">
           <BuildingButton v-for="building in buildings" :building="building" :disabled="cookies<building.price" @click="buyBuilding(building)"></BuildingButton>
        </div>
    </div>
</template>

<style scoped>
/* Jõuluvärvid */
.xmas-left {
    background-color: #1b4d3e;   /* kuusk */
    color: #fffaf0;
}

.xmas-middle {
    position: relative;
    overflow: hidden;
    min-height: 100vh;
    background: linear-gradient(#0e2a47, #2c5d8a);   /* talveöö */
}

.xmas-right {
    background-color: #8b1e2d;   /* jõulupunane */
    color: #fffaf0;
}

.xmas-left h1,
.xmas-left h3 {
    color: #fffaf0;
}

.xmas-left h1 {
    margin-top: 1rem;
    font-size: 2.2rem;
    font-weight: 800;
}

.xmas-left h3 {
    font-size: 1.2rem;
}

/* Piparkook, mis klõpsamisel veidi väheneb */
.cookie-area {
    position: relative;
    display: inline-block;
    cursor: pointer;
    user-select: none;
}

.cookie {
    display: inline-block;
    font-size: 180px;
    line-height: 1.2;
    transition: transform 0.08s;
}

.cookie-area:active .cookie {
    transform: scale(0.92);
}

/* Lumehelves, mis kukub piparkoogi kohalt alla */
.click-flake {
    position: absolute;
    top: 10%;
    font-size: 28px;
    color: #ffffff;
    pointer-events: none;
    animation: drop 1.2s ease-in forwards;
}

@keyframes drop {
    from { transform: translateY(0) rotate(0deg); opacity: 1; }
    to   { transform: translateY(220px) rotate(calc(var(--spin) * 180deg)); opacity: 0; }
}

/* Jõulutuled üleval */
.lights {
    display: flex;
    justify-content: space-around;
    position: relative;
    z-index: 1;
    padding-top: 0.5rem;
    border-top: 2px solid #2b2b2b;
}

.bulb {
    width: 14px;
    height: 20px;
    border-radius: 50%;
    animation: blink 1.2s ease-in-out infinite;
}

@keyframes blink {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.35; }
}

.greeting {
    position: relative;
    z-index: 1;
    margin-top: 40vh;
    font-size: 2rem;
    font-weight: 700;
    color: #fffaf0;
}

@media (prefers-reduced-motion: reduce) {
    .bulb, .click-flake { animation: none; }
}
</style>
