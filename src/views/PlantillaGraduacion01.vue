<script setup>
import {
  PhWhatsappLogo, PhMapPin, PhCalendarCheck, PhGift, PhStar, PhCrown,
  PhLockKey, PhMagicWand, PhMagnifyingGlassPlus, PhX, PhGraduationCap
} from '@phosphor-icons/vue'

import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useRoute } from 'vue-router'

// Componentes Globales Existentes
import Navbar from '../components/Navbar.vue'
import CuentaRegresiva from '../components/CuentaRegresiva.vue'
import BotonAccion from '../components/BotonAccion.vue'
import ReproductorMusica from '../components/ReproductorMusica.vue'
import ModalRegalos from '../components/ModalRegalos.vue'
import Cronograma from '../components/Cronograma.vue'
import CodigoVestimenta from '../components/CodigoVestimenta.vue'
import DemoSwitcherGraduacion from '../components/DemoSwitcherGraduacion.vue'
import ModalGeneradorLinks from '../components/ModalGeneradorLinks.vue'
import EfectoConfetiGlobos from '../components/EfectoConfetiGlobos.vue'

// Componentes Nuevos de Graduación
import SeccionLogroAcademico from '../components/SeccionLogroAcademico.vue'
import SeccionAgradecimientos from '../components/SeccionAgradecimientos.vue'

const props = defineProps({
  datos: { type: Object, required: true }
})

const route = useRoute()
const modalAbierto = ref(false)

// --- LÓGICA DE PLANES ---
const planVisualizado = ref(props.datos.esDemo ? 'premium' : props.datos.plan)
const actualizarPlan = (nuevoPlan) => { planVisualizado.value = nuevoPlan }

const esGold = computed(() => ['gold', 'premium'].includes(planVisualizado.value))
const esPremium = computed(() => planVisualizado.value === 'premium')

// --- GALERÍA INTELIGENTE ---
const fotosVisibles = computed(() => {
  if (!props.datos.galeria) return []
  return esPremium.value ? props.datos.galeria : props.datos.galeria.slice(0, 6)
})

// --- NOMBRE PERSONALIZADO (Solo Premium) ---
const nombreInvitado = computed(() => {
  if (!esPremium.value) return null
  if (route.query.invitado) return route.query.invitado
  if (props.datos.esDemo) return 'Familia Pérez'
  return null
})

// --- MODO ANFITRIÓN ---
const showGenerador = ref(false)
const esAdmin = computed(() => route.query.admin === 'true' || props.datos.esDemo)
const urlActual = computed(() => typeof window !== 'undefined' ? window.location.href : '')

// --- LIGHTBOX GALERÍA ---
const fotoEnGrande = ref(null)
const abrirFoto = (f) => { fotoEnGrande.value = f; document.body.style.overflow = 'hidden' }
const cerrarFoto = () => { fotoEnGrande.value = null; document.body.style.overflow = '' }

// --- FECHA LÍMITE CONFIRMACIÓN (15 días antes) ---
const fechaLimiteConfirmacion = computed(() => {
  if (!props.datos.fecha) return ''
  const fecha = new Date(props.datos.fecha)
  fecha.setDate(fecha.getDate() - 15)
  return fecha.toLocaleDateString('es-BO', { day: 'numeric', month: 'long' })
})

onMounted(() => {
  document.title = `Graduación de ${props.datos.nombre} | Invitación`
})

onUnmounted(() => {
  document.body.style.overflow = ''
})
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-800 overflow-x-hidden font-sans selection:bg-amber-200 selection:text-slate-900">
    
    <Navbar />

    <!-- PORTADA -->
    <header class="relative min-h-[100dvh] w-full flex flex-col justify-center items-center text-center overflow-hidden bg-slate-950">
      <div class="absolute inset-0 z-0">
        <img
          :src="datos.fotoPortada"
          :alt="'Portada de graduación de ' + datos.nombre"
          class="w-full h-full object-cover opacity-50"
        />
        <div class="absolute inset-0 bg-gradient-to-b from-slate-950/70 via-slate-950/40 to-slate-950"></div>
      </div>

      <EfectoConfetiGlobos />

      <!-- Etiqueta Invitado VIP -->
      <div class="absolute top-[12vh] z-30 w-full flex justify-center px-4">
        <transition name="fade" mode="out-in">
          <div v-if="esPremium && nombreInvitado" key="vip">
            <div class="bg-amber-500/20 backdrop-blur-md border border-amber-400/50 px-8 py-2 rounded-full shadow-lg">
              <p class="text-amber-200 text-sm font-bold tracking-widest uppercase flex items-center gap-2">
                <PhCrown weight="fill" class="text-amber-400" />
                <span>Para {{ nombreInvitado }}</span>
              </p>
            </div>
          </div>
          <div v-else-if="!esPremium && esGold" key="upgrade">
            <p class="inline-flex items-center gap-2 text-[10px] md:text-xs font-bold text-white bg-black/40 backdrop-blur-md px-5 py-2 rounded-full border border-white/20">
              <PhLockKey weight="fill" class="text-amber-400" />
              Personaliza con <span class="text-amber-300 font-black uppercase ml-1">Plan Premium</span>
            </p>
          </div>
        </transition>
      </div>

      <!-- Título Principal -->
      <div class="relative z-20 text-white space-y-5 px-4 pt-10 max-w-3xl">
        <div class="inline-flex items-center gap-2 text-amber-400 uppercase tracking-[0.4em] text-xs md:text-sm font-bold">
          <PhGraduationCap :size="20" weight="fill" />
          <span>Mi Graduación</span>
        </div>

        <h1 class="font-serif text-5xl md:text-7xl font-bold tracking-tight drop-shadow-lg leading-tight">
          {{ datos.nombre }}
        </h1>

        <p v-if="datos.promocion" class="text-amber-300/90 tracking-[0.3em] uppercase text-sm font-semibold">
          {{ datos.promocion }}
        </p>

        <div class="pt-4">
          <p class="text-base md:text-lg font-light tracking-widest border-t border-b border-amber-400/40 py-3 inline-block px-10 backdrop-blur-[2px]">
            {{ new Date(datos.fecha).toLocaleDateString('es-BO', { day: 'numeric', month: 'long', year: 'numeric' }) }}
          </p>
        </div>
      </div>

      <div class="absolute bottom-10 z-20 animate-bounce opacity-70">
        <div class="flex flex-col items-center gap-2">
          <span class="text-[10px] text-amber-200 uppercase tracking-[0.2em]">Desliza</span>
          <div class="w-[1px] h-12 bg-amber-400/60 mx-auto"></div>
        </div>
      </div>
    </header>

    <!-- FRASE Y CUENTA REGRESIVA -->
    <section class="py-20 px-6 max-w-3xl mx-auto text-center space-y-10">
      <div class="w-16 h-px bg-amber-400 mx-auto"></div>
      <p class="font-serif text-2xl md:text-3xl italic text-slate-700 leading-relaxed">
        "{{ datos.frase }}"
      </p>
      <div class="w-16 h-px bg-amber-400 mx-auto"></div>

      <div class="py-4">
        <p class="uppercase tracking-widest text-xs font-bold mb-8 text-slate-400">Faltan</p>
        <CuentaRegresiva :fechaObjetivo="datos.fecha" />
      </div>
    </section>

    <!-- LOGRO ACADÉMICO (Componente Reutilizable) -->
    <SeccionLogroAcademico
      v-if="datos.titulo"
      :titulo="datos.titulo"
      :institucion="datos.institucion"
      :promocion="datos.promocion"
      colorAcento="text-amber-400"
      bgTarjeta="bg-slate-900 text-white border-amber-500/30"
    />

    <!-- UBICACIÓN Y RECEPCIÓN -->
    <section v-if="datos.ubicacion" class="py-20 bg-white">
      <div class="max-w-5xl mx-auto px-6 grid md:grid-cols-2 gap-14 items-center">
        <div v-if="datos.fotoSegunda" class="relative group">
          <div class="absolute -inset-2 bg-amber-100 rounded-2xl transform rotate-2 transition-transform group-hover:rotate-0"></div>
          <div class="relative rounded-2xl overflow-hidden border-4 border-white shadow-xl h-[460px]">
            <img :src="datos.fotoSegunda" class="w-full h-full object-cover" :alt="datos.nombre" />
          </div>
        </div>

        <div class="space-y-8 text-center md:text-left">
          <div>
            <h2 class="font-serif text-4xl font-bold text-slate-900 mb-3">Acto y Celebración</h2>
            <p class="text-slate-500 leading-relaxed">
              Acompáñame a celebrar este logro tan especial junto a mi familia y amigos.
            </p>
          </div>

          <div class="space-y-6">
            <div class="flex flex-col md:flex-row items-center md:items-start gap-4">
              <div class="w-12 h-12 rounded-full bg-amber-50 flex items-center justify-center text-amber-600 shrink-0">
                <PhMapPin :size="24" />
              </div>
              <div>
                <strong class="block text-xl text-slate-800 font-serif">{{ datos.ubicacion.nombreLugar }}</strong>
                <span class="text-sm text-slate-500 block mt-1">{{ datos.ubicacion.direccion }}</span>
              </div>
            </div>

            <div class="flex flex-col md:flex-row items-center md:items-start gap-4">
              <div class="w-12 h-12 rounded-full bg-amber-50 flex items-center justify-center text-amber-600 shrink-0">
                <PhCalendarCheck :size="24" />
              </div>
              <div>
                <strong class="block text-xl text-slate-800 font-serif capitalize">
                  {{ new Date(datos.fecha).toLocaleDateString('es-BO', { weekday: 'long', day: 'numeric', month: 'long' }) }}
                </strong>
                <span class="text-sm text-slate-500 block mt-1">
                  Hora: {{ new Date(datos.fecha).toLocaleTimeString('es-BO', { hour: '2-digit', minute: '2-digit' }) }}
                </span>
              </div>
            </div>
          </div>

          <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start pt-4">
            <BotonAccion
              texto="Ver Mapa"
              :icono="PhMapPin"
              :url="datos.ubicacion.linkGps"
              color="bg-slate-900 text-white hover:bg-slate-800 border-none shadow-lg px-8"
            />
            <BotonAccion
              v-if="esGold && datos.linkCalendario"
              texto="Agendar"
              :icono="PhCalendarCheck"
              :url="datos.linkCalendario"
              color="bg-white text-amber-700 border border-amber-300 hover:bg-amber-50 shadow-md px-8"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- CRONOGRAMA Y VESTIMENTA (Gold / Premium) -->
<section v-if="esGold" class="bg-slate-50 py-20 border-t border-slate-200">
  <div class="max-w-4xl mx-auto px-4">
    <Cronograma
      v-if="datos.agenda"
      :eventos="datos.agenda"
      colorTitulo="text-slate-900 font-bold"
      colorLinea="border-amber-300"
      colorPunto="bg-amber-500 border-white"
      colorCardBg="bg-white border-amber-200/70"
      colorHora="text-amber-600"
      colorIcono="text-amber-500"
      colorTexto="text-slate-800"
      fuenteTitulo="font-serif"
    />

    <div v-if="datos.agenda && datos.vestimenta" class="my-16 h-px bg-amber-200/60 w-1/2 mx-auto"></div>

    <CodigoVestimenta
      v-if="datos.vestimenta"
      :tipo="datos.vestimenta.tipo"
      :nota="datos.vestimenta.nota"
      colorFondo="bg-white"
      colorBorde="border-amber-200/80"
      colorCirculo="bg-slate-900 shadow-md"
      colorIcono="text-amber-400"
      colorTitulo="text-slate-900 font-serif font-bold"
      colorResalte="text-amber-600"
      colorNotaBg="bg-amber-50 border border-amber-200/60"
      colorNotaTexto="text-slate-700"
    />
  </div>
</section>

    <!-- GALERÍA -->
    <section v-if="esGold && datos.galeria" class="py-20 bg-white">
      <div class="text-center mb-12">
        <h2 class="font-serif text-4xl font-bold text-slate-900 mb-2">Recuerdos del Camino</h2>
        <p class="text-amber-600 uppercase tracking-widest text-xs font-bold">Galería</p>
      </div>

      <div class="max-w-6xl mx-auto px-4 columns-2 md:columns-4 gap-4 space-y-4">
        <div
          v-for="(foto, index) in fotosVisibles"
          :key="index"
          class="relative group cursor-pointer overflow-hidden rounded-lg break-inside-avoid"
          @click="abrirFoto(foto)"
        >
          <img
            :src="foto"
            :alt="'Foto ' + (index + 1) + ' de ' + datos.nombre"
            class="w-full h-auto object-cover transition-transform duration-500 group-hover:scale-110"
            loading="lazy"
          />
          <div class="absolute inset-0 bg-slate-900/30 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center text-white">
            <PhMagnifyingGlassPlus :size="32" />
          </div>
        </div>
      </div>

      <div v-if="!esPremium && datos.galeria.length > 6" class="text-center mt-12">
        <p class="text-slate-500 text-xs italic border border-slate-200 inline-flex items-center gap-2 px-8 py-3 rounded-full bg-slate-50">
          <PhLockKey weight="fill" class="text-amber-500" />
          <span>+ {{ datos.galeria.length - 6 }} fotos más en <strong class="text-slate-700">Plan Premium</strong></span>
        </p>
      </div>
    </section>

    <!-- LIGHTBOX -->
    <Transition name="fade">
      <div v-if="fotoEnGrande" class="fixed inset-0 z-[100] bg-black/95 backdrop-blur-md flex items-center justify-center p-4" @click="cerrarFoto">
        <button class="absolute top-6 right-6 z-[110] text-white bg-white/10 p-3 rounded-full hover:bg-white/20 transition" @click.stop="cerrarFoto">
          <PhX :size="32" />
        </button>
        <img :src="fotoEnGrande" class="max-w-full max-h-[90vh] object-contain rounded shadow-2xl" @click.stop />
      </div>
    </Transition>

    <!-- AGRADECIMIENTOS (Componente Reutilizable) -->
    <SeccionAgradecimientos
      v-if="datos.agradecimientos"
      :lista="datos.agradecimientos"
      colorAcento="text-amber-600"
      bgSeccion="bg-slate-50"
    />

    <!-- REGALOS Y CONFIRMACIÓN -->
    <section class="py-24 px-4 bg-slate-100">
      <div class="max-w-lg mx-auto bg-white rounded-2xl shadow-xl overflow-hidden border border-slate-200">
        <div class="h-1.5 w-full bg-gradient-to-r from-slate-800 via-amber-500 to-slate-800"></div>

        <div class="p-10 space-y-10">
          <div v-if="datos.regalos" class="text-center space-y-4">
            <div class="w-14 h-14 bg-amber-50 rounded-full flex items-center justify-center mx-auto text-amber-600">
              <PhGift :size="32" />
            </div>
            <h3 class="font-serif text-3xl font-bold text-slate-900">Detalle de Regalo</h3>
            <p class="text-slate-500 text-sm leading-relaxed px-4">
              Tu presencia es lo más importante. Si deseas tener un detalle especial:
            </p>
            <button
              @click="modalAbierto = true"
              class="px-8 py-3 border border-amber-400 text-amber-700 rounded-full text-xs font-bold uppercase tracking-widest hover:bg-amber-50 transition-colors"
            >
              Ver Opciones
            </button>
          </div>

          <div v-if="datos.regalos" class="border-t border-slate-100"></div>

          <div class="text-center space-y-4">
            <h3 class="font-serif text-3xl font-bold text-slate-900">Confirmar Asistencia</h3>
            <p class="text-slate-500 text-sm">
              Por favor confirma antes del:
              <span class="font-bold text-amber-600 block mt-1 text-base">{{ fechaLimiteConfirmacion }}</span>
            </p>
            <div class="pt-2 w-full">
              <BotonAccion
                texto="Confirmar por WhatsApp"
                :icono="PhWhatsappLogo"
                :url="`https://wa.me/${datos.contacto.whatsapp}?text=Hola,%20confirmo%20mi%20asistencia%20a%20la%20graduación%20de%20${datos.nombre}`"
                color="bg-slate-900 text-amber-400 hover:bg-slate-800 w-full shadow-lg py-4"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <footer class="bg-slate-950 text-slate-400 py-12 text-center text-xs">
      <p class="mb-2 tracking-widest uppercase">Graduación {{ datos.nombre }}</p>
      <p>Diseño exclusivo por <span class="text-amber-400 font-bold">Yupa Studio</span></p>
    </footer>

    <ReproductorMusica v-if="datos.musica" :songUrl="datos.musica" colorBoton="bg-slate-900 text-amber-400 border-amber-500/40" />

    <ModalRegalos
      v-if="datos.regalos"
      :mostrar="modalAbierto"
      :cuentas="datos.regalos"
      @cerrar="modalAbierto = false"
    />

    <DemoSwitcherGraduacion
      v-if="datos.esDemo"
      @cambioPlan="actualizarPlan"
    />

    <div v-if="esAdmin && esPremium" class="fixed bottom-24 left-4 z-[90]">
      <button
        @click="showGenerador = true"
        class="bg-slate-900 text-white px-4 py-3 rounded-full shadow-2xl flex items-center gap-3 border border-amber-500/50 hover:scale-105 transition-transform"
      >
        <div class="bg-amber-500 text-slate-950 rounded-full p-1">
          <PhMagicWand weight="fill" />
        </div>
        <div class="text-left leading-none pr-2">
          <p class="text-[9px] text-amber-300 font-bold uppercase tracking-wider">Modo Anfitrión</p>
          <p class="text-sm font-bold">Crear Invitación</p>
        </div>
      </button>
    </div>

    <ModalGeneradorLinks
      :isOpen="showGenerador"
      :urlBase="urlActual"
      :nombreFestejado="datos.nombre"
      tipoEvento="graduacion"
      colorHeader="bg-gradient-to-r from-slate-800 to-amber-600"
      @close="showGenerador = false"
    />

  </div>
</template>

<style scoped>
.fade-enter-active, .fade-leave-active { transition: opacity 0.4s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>