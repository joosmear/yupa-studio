<script setup>
import { PhGraduationCap, PhMedal } from '@phosphor-icons/vue'

defineProps({
  titulo: { type: String, required: true },
  institucion: { type: String, default: '' },
  promocion: { type: String, default: '' },
  colorAcento: { type: String, default: 'text-amber-500' },
  bgTarjeta: { type: String, default: 'bg-slate-900 text-white border-amber-500/30' }
})
</script>

<template>
  <section class="py-12 px-6">
    <div :class="['max-w-3xl mx-auto rounded-2xl p-8 md:p-12 text-center border shadow-xl relative overflow-hidden', bgTarjeta]">
      <div class="flex justify-center mb-4">
        <div class="w-14 h-14 rounded-full bg-white/10 flex items-center justify-center">
          <PhGraduationCap :size="32" :class="colorAcento" weight="duotone" />
        </div>
      </div>

      <p v-if="promocion" :class="['uppercase tracking-[0.3em] text-xs font-bold mb-2', colorAcento]">
        {{ promocion }}
      </p>

      <h2 class="text-2xl md:text-4xl font-serif font-bold mb-3 leading-snug">
        {{ titulo }}
      </h2>

      <div v-if="institucion" class="inline-flex items-center gap-2 text-sm opacity-80 mt-2">
        <PhMedal :size="18" :class="colorAcento" />
        <span>{{ institucion }}</span>
      </div>
    </div>
  </section>
</template>