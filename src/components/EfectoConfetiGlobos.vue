<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import confetti from 'canvas-confetti'

const props = defineProps({
  activarConfeti: { type: Boolean, default: true },
  activarGlobos: { type: Boolean, default: true },
  coloresConfeti: {
    type: Array,
    default: () => ['#D4AF37', '#FFD700', '#F3C623', '#B8860B', '#FFF3B0', '#E5B80B']
  },
  // Paleta metálica: [brillo, color base, sombra]
  estilosGlobos: {
    type: Array,
    default: () => [
      { luz: '#FFF8DC', base: '#D4AF37', sombra: '#785A12' }, // Oro clásico
      { luz: '#FFFFFF', base: '#E6C97A', sombra: '#9C7A2C' }, // Champán
      { luz: '#94A3B8', base: '#1E293B', sombra: '#020617' }, // Negro/Azul satinado
      { luz: '#FEF08A', base: '#C59B27', sombra: '#6B4E0A' }, // Oro viejo
      { luz: '#FFFBEB', base: '#E5B80B', sombra: '#854D0E' }  // Oro brillante
    ]
  },
  intervaloMin: { type: Number, default: 3500 },
  intervaloMax: { type: Number, default: 6000 }
})

const canvasConfeti = ref(null)
let myConfetti = null
let timerConfeti = null

// Posiciones, tamaños y profundidad (blur sutil en los del fondo)
const globosConfig = [
  { pos: 'left-[6%]',  anim: 'animate-balloon-rise-1', w: 58, h: 70, delay: '0s',   blur: '' },
  { pos: 'left-[20%]', anim: 'animate-balloon-rise-2', w: 38, h: 46, delay: '2s',   blur: 'blur-[1px] opacity-60' },
  { pos: 'left-[72%]', anim: 'animate-balloon-rise-3', w: 64, h: 78, delay: '0.8s', blur: '' },
  { pos: 'left-[86%]', anim: 'animate-balloon-rise-1', w: 46, h: 56, delay: '3.5s', blur: 'blur-[0.5px] opacity-75' },
  { pos: 'left-[45%]', anim: 'animate-balloon-rise-2', w: 34, h: 42, delay: '5s',   blur: 'blur-[1.5px] opacity-50' }
]

const lanzarConfeti = () => {
  if (!myConfetti) return
  myConfetti({
    origin: { y: -0.1, x: 0.5 },
    spread: 150,
    startVelocity: 55,
    particleCount: 140,
    colors: props.coloresConfeti,
    gravity: 1.05,
    ticks: 300,
    scalar: 0.9,
    disableForReducedMotion: true
  })
}

const iniciarBucleConfeti = () => {
  lanzarConfeti()
  const tiempoAleatorio = Math.floor(
    Math.random() * (props.intervaloMax - props.intervaloMin + 1) + props.intervaloMin
  )
  timerConfeti = setTimeout(iniciarBucleConfeti, tiempoAleatorio)
}

onMounted(() => {
  if (props.activarConfeti && canvasConfeti.value) {
    myConfetti = confetti.create(canvasConfeti.value, {
      resize: true,
      useWorker: true
    })
    timerConfeti = setTimeout(iniciarBucleConfeti, 600)
  }
})

onUnmounted(() => {
  if (timerConfeti) clearTimeout(timerConfeti)
  if (myConfetti) myConfetti.reset()
})
</script>

<template>
  <!-- Confeti -->
  <canvas
    v-if="activarConfeti"
    ref="canvasConfeti"
    class="absolute inset-0 w-full h-full pointer-events-none z-40"
  ></canvas>

  <!-- Globos Metálicos 3D -->
  <div v-if="activarGlobos" class="absolute inset-0 z-10 pointer-events-none overflow-hidden">
    <div
      v-for="(globo, index) in globosConfig"
      :key="index"
      class="absolute bottom-[-130px]"
      :class="[globo.pos, globo.anim, globo.blur]"
      :style="{ animationDelay: globo.delay }"
    >
      <div
        class="globo-metalico relative"
        :style="{
          width: globo.w + 'px',
          height: globo.h + 'px',
          background: `radial-gradient(circle at 30% 25%, ${estilosGlobos[index % estilosGlobos.length].luz} 0%, ${estilosGlobos[index % estilosGlobos.length].base} 40%, ${estilosGlobos[index % estilosGlobos.length].sombra} 100%)`
        }"
      ></div>
    </div>
  </div>
</template>

<style scoped>
.globo-metalico {
  border-radius: 50% 50% 50% 50% / 45% 45% 55% 55%;
  box-shadow:
    inset -6px -10px 18px rgba(0, 0, 0, 0.35),
    0 10px 25px rgba(212, 175, 55, 0.18);
}

/* Reflejo de luz tipo helio/metalizado */
.globo-metalico::before {
  content: '';
  position: absolute;
  top: 14%;
  left: 20%;
  width: 22%;
  height: 30%;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.35);
  transform: rotate(-25deg);
  filter: blur(1px);
}

/* Hilo fino dorado */
.globo-metalico::after {
  content: '';
  position: absolute;
  top: 100%;
  left: 50%;
  width: 1px;
  height: 55px;
  background: linear-gradient(to bottom, rgba(212, 175, 55, 0.6), transparent);
  transform: translateX(-50%);
}

@keyframes balloonRise1 {
  0% { transform: translateY(0) translateX(0) rotate(0deg); opacity: 0; }
  12% { opacity: 0.78; }
  50% { transform: translateY(-55vh) translateX(15px) rotate(3deg); }
  100% { transform: translateY(-125vh) translateX(-8px) rotate(-3deg); opacity: 0; }
}
.animate-balloon-rise-1 { animation: balloonRise1 12s ease-in-out infinite; }

@keyframes balloonRise2 {
  0% { transform: translateY(0) translateX(0) rotate(0deg); opacity: 0; }
  12% { opacity: 0.65; }
  50% { transform: translateY(-60vh) translateX(-20px) rotate(-3deg); }
  100% { transform: translateY(-130vh) translateX(10px) rotate(3deg); opacity: 0; }
}
.animate-balloon-rise-2 { animation: balloonRise2 16s ease-in-out infinite; }

@keyframes balloonRise3 {
  0% { transform: translateY(0) translateX(0); opacity: 0; }
  12% { opacity: 0.82; }
  100% { transform: translateY(-120vh) translateX(8px); opacity: 0; }
}
.animate-balloon-rise-3 { animation: balloonRise3 10s linear infinite; }
</style>