<script setup>
import { PhHeart } from '@phosphor-icons/vue'

defineProps({
  lista: { type: Array, required: true },
  tituloSeccion: { type: String, default: 'Con Especial Gratitud' },
  colorAcento: { type: String, default: 'text-amber-600' },
  bgSeccion: { type: String, default: 'bg-slate-50' }
})
</script>

<template>
  <section :class="['py-20 px-6', bgSeccion]">
    <div class="max-w-4xl mx-auto text-center space-y-10">
      <div class="space-y-2">
        <PhHeart :size="28" weight="fill" :class="['mx-auto', colorAcento]" />
        <h2 class="text-3xl md:text-4xl font-serif font-bold text-slate-800">
          {{ tituloSeccion }}
        </h2>
      </div>

      <div class="grid sm:grid-cols-2 gap-6">
        <div
          v-for="(item, index) in lista"
          :key="index"
          class="bg-white p-6 rounded-xl shadow-sm border border-slate-200/80"
        >
          <p :class="['text-xs uppercase tracking-widest font-bold mb-2', colorAcento]">
            {{ item.rol }}
          </p>
          <p class="text-lg font-serif text-slate-800 font-medium">
            {{ item.nombres }}
          </p>
        </div>
      </div>
    </div>
  </section>
</template>