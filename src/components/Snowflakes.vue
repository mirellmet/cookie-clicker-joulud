<template>
  <div class="snow" aria-hidden="true">
    <span
      v-for="flake in flakes"
      :key="flake.id"
      class="flake"
      :style="{
        left: flake.x + '%',
        fontSize: flake.size + 'px',
        opacity: flake.opacity,
        animationDuration: flake.speed + 's',
        animationDelay: flake.wait + 's',
      }"
    >{{ flake.char }}</span>
  </div>
</template>

<script setup>
// Lumehelbed sajavad ülevalt alla ja kõiguvad küljelt küljele
const chars = ['❄', '❅', '❆'];

const flakes = [];
for (let i = 0; i < 35; i++) {
  flakes.push({
    id: i,
    x: Math.random() * 100,
    size: 12 + Math.random() * 20,
    opacity: 0.5 + Math.random() * 0.5,
    speed: 8 + Math.random() * 8,
    wait: -Math.random() * 16,
    char: chars[i % chars.length],
  });
}
</script>

<style scoped>
.snow {
  position: absolute;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
}

.flake {
  position: absolute;
  top: -40px;
  color: #ffffff;
  animation-name: snowfall;
  animation-timing-function: linear;
  animation-iteration-count: infinite;
}

@keyframes snowfall {
  0%   { transform: translate(0, 0); }
  25%  { transform: translate(15px, 27vh); }
  50%  { transform: translate(-15px, 55vh); }
  75%  { transform: translate(15px, 82vh); }
  100% { transform: translate(0, 110vh); }
}

@media (prefers-reduced-motion: reduce) {
  .flake { animation: none; }
}
</style>
