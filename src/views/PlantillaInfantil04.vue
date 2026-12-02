<script setup>
  import { 
    PhWhatsappLogo, PhMapPin, PhCalendarCheck, PhGift, 
    PhMusicNotes, PhConfetti, PhX, PhPause, PhSmileyWink,
    PhClock, PhSparkle, PhCrown, PhRainbow, PhBalloon, PhQuotes, PhHeart, PhHandHeart,
    PhCloud, PhCloudSun, PhImages, PhStar, PhPlayCircle,  PhLockKey, PhVideo, PhMagicWand,
    PhRocket, PhSmiley // Iconos ideales para Plim Plim
  } from '@phosphor-icons/vue'
  
  import { ref, computed, onMounted, onUnmounted } from 'vue'
  import { useRoute } from 'vue-router'
  import confetti from 'canvas-confetti'
  import ImagenSegura from '../components/ImagenSegura.vue'
  
  import CuentaRegresiva from '../components/CuentaRegresiva.vue'
  import BotonAccion from '../components/BotonAccion.vue'
  import ModalRegalosInfantil from '../components/ModalRegalosInfantil.vue' 
  import CronogramaInfantil from '../components/CronogramaInfantil.vue'
  import DemoSwitcherInfantil from '../components/DemoSwitcherInfantil.vue'
  import ReproductorMusica from '../components/ReproductorMusica.vue'
  import ModalGeneradorLinks from '../components/ModalGeneradorLinks.vue'
  import Navbar from '../components/Navbar.vue'

  const props = defineProps({ datos: { type: Object, required: true } })
  const route = useRoute()
  const modalRegalosOpen = ref(false)
  
  const canvasConfeti = ref(null)
  let myConfetti = null 
  let timerConfeti = null

  const planVisualizado = ref(props.datos.esDemo ? 'magico' : props.datos.plan) 
  const actualizarPlan = (nuevoPlan) => { planVisualizado.value = nuevoPlan }
  
  const esArcoiris = computed(() => ['arcoiris', 'magico'].includes(planVisualizado.value))
  const esMagico = computed(() => ['magico'].includes(planVisualizado.value))

  const nombreInvitado = computed(() => {
    if (!esMagico.value) return null
    if (route.query.invitado) return route.query.invitado
    if (props.datos.esDemo) return 'Familia Pérez' 
    return null
  })

  const fotoEnGrande = ref(null)
  const fotosVisibles = computed(() => {
    if (!props.datos.galeria) return []
    const limite = esMagico.value ? 12 : 6
    return props.datos.galeria.slice(0, limite)
  })

  const obtenerUrlFoto = (item) => typeof item === 'string' ? item : item.url
  const obtenerDescFoto = (item) => typeof item === 'string' ? '' : item.descripcion

  const abrirFoto = (fotoUrl) => { 
    fotoEnGrande.value = fotoUrl; 
    document.body.style.overflow = 'hidden' 
  }
  const cerrarFoto = () => { 
    fotoEnGrande.value = null; 
    document.body.style.overflow = '' 
  }

  // --- FUNCIÓN CONFETI (COLORES PLIM PLIM) ---
  const lanzarConfetiExplosion = () => {
    if (!myConfetti) return

    // Rojo, Amarillo, Azul Rey y Blanco (Colores oficiales)
    const coloresPlimPlim = ['#EF4444', '#FACC15', '#1D4ED8', '#FFFFFF', '#3B82F6'];

    myConfetti({
      origin: { y: -0.1, x: 0.5 }, 
      spread: 160,                
      startVelocity: 60,          
      particleCount: 200,         
      colors: coloresPlimPlim,
      gravity: 1.1, 
      ticks: 300,   
      scalar: 1.2, // Partículas un poco más grandes y festivas               
      disableForReducedMotion: true
    });
  }

  const iniciarBucleConfeti = () => {
    lanzarConfetiExplosion()
    const tiempoAleatorio = Math.floor(Math.random() * (5000 - 3000 + 1) + 3000)
    timerConfeti = setTimeout(iniciarBucleConfeti, tiempoAleatorio)
  }

  onMounted(() => {
    document.title = `¡El cumple de ${props.datos.nombre}!`
    // Clase de scroll temática
    document.body.classList.add('scroll-plim-plim')

    if (canvasConfeti.value) {
      myConfetti = confetti.create(canvasConfeti.value, {
        resize: true,
        useWorker: true
      })
      timerConfeti = setTimeout(iniciarBucleConfeti, 500)
    }
  })

  onUnmounted(() => {
    document.body.classList.remove('scroll-plim-plim')
    if (timerConfeti) clearTimeout(timerConfeti)
    if (myConfetti) myConfetti.reset()
  })

  const showGenerador = ref(false)
  const esAdmin = computed(() => route.query.admin === 'true' || props.datos.esDemo)
  const urlActual = computed(() => typeof window !== 'undefined' ? window.location.href : '')
</script>

<template>
  <div class="min-h-screen bg-white text-slate-700 font-fredoka overflow-x-hidden selection:bg-red-100 selection:text-red-500">
    
    <header class="relative min-h-[100dvh] w-full flex flex-col items-center justify-start overflow-hidden pt-2 md:pt-6 pb-32 md:pb-40 transform-gpu">
        
      <canvas ref="canvasConfeti" class="absolute inset-0 w-full h-full pointer-events-none z-50"></canvas>

      <div class="absolute inset-0 z-0 overflow-hidden bg-sky-300">
         <img src="/assets/infantil/fondo-plimplim.webp" alt="Fondo Circo Plim Plim" class="w-full h-full object-cover object-top" />
         <div class="absolute inset-0 bg-gradient-to-b from-transparent via-transparent to-black/10 z-10 pointer-events-none"></div>
      </div>

    <div class="absolute top-[18%] md:top-[12%] left-1/2 -translate-x-1/2 w-[150vw] md:w-[90vw] h-[75vw] md:h-[45vw] z-10 pointer-events-none">
         <div class="w-full h-full animate-rainbow-loop">
            <div class="w-full h-[200%] rounded-full border-[15px] md:border-[25px] border-red-500"
                 style="box-shadow: inset 0 0 0 15px #facc15, inset 0 0 0 30px #4ade80, inset 0 0 0 45px #3b82f6;">
            </div>
         </div>
      </div>

      <div class="absolute inset-0 z-20 pointer-events-none overflow-hidden">
        <PhStar weight="fill" class="absolute top-[15%] left-[5%] md:left-[10%] animate-pulse text-yellow-300 text-3xl md:text-5xl" />
        <PhStar weight="fill" class="absolute top-[25%] right-[5%] md:right-[12%] animate-spin-slow text-yellow-400 text-3xl md:text-4xl" />
        <PhStar weight="fill" class="absolute top-[45%] left-[8%] animate-pulse text-yellow-500 text-2xl md:text-3xl" style="animation-delay: 1.5s;" />
        
        <PhHeart weight="fill" class="absolute top-[32%] left-[15%] animate-bounce text-red-500 text-4xl md:text-5xl" style="animation-duration: 3s;" />
        <PhHeart weight="fill" class="absolute top-[40%] right-[10%] animate-pulse text-red-400 text-3xl md:text-4xl transform rotate-12" style="animation-delay: 0.5s;" />
        
        <PhSparkle weight="fill" class="absolute top-[20%] left-[20%] animate-spin-slow text-blue-300 text-2xl" />
        <PhSparkle weight="fill" class="absolute top-[35%] right-[18%] animate-pulse text-blue-500 text-3xl" style="animation-delay: 1s;" />
      </div>

      <div class="relative z-40 w-full max-w-4xl flex flex-col items-center justify-center px-4 pt-16 md:pt-24 pb-10 md:pb-20">

        <div class="absolute top-2 left-0 w-full z-50 pointer-events-none px-4 flex justify-center">
          <transition name="fade" mode="out-in">
            <div v-if="esMagico && nombreInvitado" key="vip">
              <div class="animate-bounce-slow">
                <div class="bg-white/90 backdrop-blur-md border-[3px] border-blue-400 px-6 py-1 md:px-12 md:py-2 rounded-full shadow-lg relative transform rotate-1 inline-flex flex-col items-center text-center max-w-[90vw]">
                  <PhStar weight="fill" class="absolute -top-2 -left-2 text-yellow-400 text-xl md:text-2xl animate-pulse" />
                  <PhStar weight="fill" class="absolute -bottom-2 -right-2 text-yellow-400 text-xl md:text-2xl animate-pulse" />
                  <p class="font-pacifico text-base md:text-2xl text-blue-600 flex items-center justify-center gap-1 md:gap-2 leading-tight">
                     <span class="text-yellow-500 text-xs md:text-xl">✨</span>
                     ¡Hola {{ nombreInvitado }}!
                     <span class="text-yellow-500 text-xs md:text-xl">✨</span>
                  </p>
                  <span class="text-[7px] md:text-[10px] font-black text-blue-400 uppercase tracking-[0.2em] leading-none mt-0.5">
                    Te invito a mi cumpleaños
                  </span>
                </div>
              </div>
            </div>
          </transition>
        </div>

        <div class="relative w-65 h-65 md:w-60 md:h-60 shrink-0 z-30 animate-fade-in-up mt-4 md:mt-8">
          
          <div class="w-full h-full rounded-full p-[6px] md:p-[12px] shadow-[0_0_25px_rgba(59,130,246,0.6)] md:shadow-[0_0_40px_rgba(59,130,246,0.8)] bg-gradient-to-br from-blue-300 via-blue-500 to-blue-700 relative z-20">
            
            <div class="w-full h-full rounded-full overflow-hidden bg-white border-2 border-white">
              <img :src="datos.fotoPortada" class="w-full h-full object-cover object-top" />
            </div>
            
          </div>
          
        </div>

        <div class="text-center z-40 -mt-6 md:-mt-12 animate-fade-in-up relative w-full" style="animation-delay: 0.2s;">
          <h1 class="text-[6rem] md:text-[8rem] font-black tracking-tight leading-none transform -rotate-2 drop-shadow-xl w-full"
              style="
                font-family: 'Fredoka', sans-serif;
                font-weight: 700;
                color: #facc15; 
                -webkit-text-stroke: 0px #FFFFFF; 
                text-shadow: 0px 6px 0px #EA580C, 0px 12px 12px rgba(0,0,0,0.8) ; 
              ">
            <span class="uppercase">{{ datos.nombre.charAt(0) }}</span><span class="lowercase">{{ datos.nombre.slice(1) }}</span>
          </h1>

          <p class="text-3xl md:text-5xl font-black uppercase tracking-widest mt-1 md:mt-2 transform rotate-1"
             style="
               font-family: 'Fredoka', sans-serif;
               font-weight: 600;
               color: #FFFFFF; 
               -webkit-text-stroke: 0px #3b82f6; 
               text-shadow: 1px 5px 5px #1d4ed8, 0px 4px 4px rgba(0,0,0,0.3); 
             ">
            CUMPLE 1 AÑITO 
          </p>
        </div>

        <div class="flex flex-row flex-wrap justify-center items-center gap-3 md:gap-4 mt-6 z-40 animate-fade-in-up w-full px-2" style="animation-delay: 0.4s;">
           
           <div class="bg-white border-[3px] md:border-4 border-yellow-400 rounded-full px-4 md:px-8 py-2 md:py-3 shadow-[0_4px_0_#ca8a04] flex items-center justify-center gap-1.5 md:gap-2 transform rotate-[-2deg]">
              
              <span class="text-[10px] md:text-xl font-black uppercase text-blue-500 tracking-tight">
                {{ new Date(datos.fecha).toLocaleDateString('es-BO', { weekday: 'long' }) }}
              </span>
              
              <span class="text-2xl md:text-4xl font-black text-red-500 leading-none">
                {{ new Date(datos.fecha).toLocaleDateString('es-BO', { day: 'numeric' }) }}
              </span>
              
              <span class="text-[10px] md:text-xl font-black uppercase text-blue-500 tracking-tight">
                DE {{ new Date(datos.fecha).toLocaleDateString('es-BO', { month: 'long' }) }}
              </span>

           </div>
           
           <div class="bg-white border-[3px] md:border-4 border-blue-400 rounded-full px-5 md:px-8 py-2 md:py-3 shadow-[0_4px_0_#60a5fa] flex items-center justify-center gap-1.5 md:gap-2 transform rotate-[2deg]">
              
              <PhClock weight="fill" class="text-blue-500 text-2xl md:text-4xl" />
              
              <span class="text-base md:text-3xl font-black text-blue-600 tracking-tight">
                {{ new Date(datos.fecha).toLocaleTimeString('es-BO', { hour: '2-digit', minute: '2-digit' }) }}
              </span>
              
           </div>
           
        </div>

      </div>

      <div class="absolute bottom-0 left-0 w-full z-50 pointer-events-none flex justify-center items-end overflow-visible">
        <img 
          src="/assets/infantil/plim-plim-header.webp" 
          class="w-full h-auto max-h-[25vh] md:max-h-[45vh] object-contain object-bottom drop-shadow-2xl translate-y-[2%] scale-100 md:scale-[1.1] origin-bottom" 
          alt="Plim Plim y amigos" 
        />       
      </div>
    </header>

    

    <section class="py-16 relative bg-white overflow-hidden">
        
        <div class="absolute inset-0 pointer-events-none z-0">
           <PhHeart weight="fill" class="absolute top-4 left-[15%] text-red-100 text-6xl animate-bounce-slow" />
           <PhHeart weight="fill" class="absolute bottom-6 right-[15%] text-red-100 text-8xl animate-pulse transform rotate-12" />
           <PhStar weight="fill" class="absolute top-1/2 left-[8%] text-yellow-200 text-4xl animate-spin-slow" />
           <PhStar weight="fill" class="absolute top-1/3 right-[8%] text-yellow-200 text-5xl animate-spin-slow" />
        </div>

        <div class="relative z-10 text-center mb-10">
            <h2 class="text-4xl md:text-5xl font-black text-blue-600 font-pacifico tracking-wider drop-shadow-sm transform -rotate-1">
               ¡Falta muy poquito!
            </h2>
            <div class="w-24 h-2 bg-yellow-400 mx-auto rounded-full mt-4"></div>
        </div>

        <div class="relative z-10 flex justify-center px-2">
            <CuentaRegresiva 
              :fechaObjetivo="datos.fecha"
              colorCaja="bg-red-500 shadow-[0_6px_0_#b91c1c] md:shadow-[0_8px_0_#b91c1c] rounded-[2rem] border-[4px] md:border-[6px] border-white w-20 h-20 md:w-32 md:h-32 flex flex-col items-center justify-center transform hover:-translate-y-1 transition-transform cursor-default"
              colorNumero="text-white font-black text-3xl md:text-5xl drop-shadow-md leading-none"
              colorEtiqueta="text-yellow-300 text-[9px] md:text-xs uppercase font-black tracking-widest mt-1"
              colorSeparador="text-blue-500 font-black text-3xl md:text-5xl mt-4 hidden md:block opacity-50"
              
              colorSegundos="text-yellow-200 font-black text-3xl md:text-5xl drop-shadow-md leading-none"
            />
        </div>
    </section>

    <section class="py-24 px-4 bg-white relative overflow-hidden">
      
      <div class="absolute top-0 left-0 w-full h-20 bg-gradient-to-b from-sky-50 to-transparent"></div>
      <PhStar weight="fill" class="absolute top-10 left-10 text-yellow-300 text-5xl animate-spin-slow opacity-60" />
      <PhHeart weight="fill" class="absolute bottom-10 right-10 text-red-200 text-6xl animate-bounce-slow" />

      <div class="max-w-5xl mx-auto relative z-10">
         
         <div class="text-center mb-20 relative">
            <h2 class="font-pacifico text-4xl md:text-5xl text-blue-600 drop-shadow-sm transform -rotate-2">Con el amor de</h2>
            <div class="w-24 h-2 bg-red-500 mx-auto rounded-full mt-4"></div>
         </div>

         <div class="max-w-md mx-auto">
            
            <div class="relative bg-blue-50 rounded-[3rem] px-6 pb-8 pt-12 text-center border-[6px] border-blue-500 shadow-[0_10px_0_#1d4ed8] transform hover:-translate-y-2 hover:rotate-1 transition-all duration-300">
               
               <div class="absolute -top-16 left-1/2 -translate-x-1/2 w-32 h-32 z-20 flex items-center justify-center">
                 <img src="/assets/infantil/bam-bam.webp" alt="Papitos" class="w-full h-full object-contain drop-shadow-xl relative z-10" />
                 
                 <div class="absolute inset-2 bg-white rounded-full border-4 border-yellow-400 shadow-inner -z-0 flex items-center justify-center">
                    <PhHeart weight="fill" class="text-red-400 text-4xl opacity-20" />
                 </div>
               </div>

               <h3 class="font-pacifico text-3xl text-red-500 mb-5 mt-4">Mis Papitos</h3>
               
               <div class="bg-white/80 backdrop-blur-sm rounded-3xl py-5 px-2 border-[3px] border-dashed border-blue-300 shadow-sm">
                 <p class="font-black text-blue-700 text-2xl leading-snug">{{ datos.padres.padre }}</p>
                 <span class="inline-block text-yellow-500 font-black text-2xl my-1">&</span>
                 <p class="font-black text-blue-700 text-2xl leading-snug">{{ datos.padres.madre }}</p>
               </div>
            </div>

         </div>
      </div>
    </section>

    <section class="py-20 px-4 bg-sky-50 relative overflow-hidden">
       
       <PhCloud weight="fill" class="absolute top-10 left-[-20px] text-white text-8xl animate-float-slow" />
       <PhCloud weight="fill" class="absolute bottom-10 right-[-10px] text-white text-7xl animate-float-delayed" />

       <div class="max-w-3xl mx-auto relative mt-12 md:mt-16">
          
          <img 
            src="/assets/infantil/acuarela.webp" 
            alt="Acuarela" 
            class="absolute -top-16 -right-2 md:-top-24 md:-right-8 w-28 md:w-40 z-20 animate-bounce-slow drop-shadow-xl transform rotate-6" 
          />

          <div class="bg-white rounded-[3rem] p-6 md:p-12 border-[8px] border-blue-500 shadow-[0_12px_0_#1d4ed8] text-center relative z-10 transform transition-transform duration-300">

             <PhStar weight="fill" class="absolute top-8 left-8 text-yellow-300 text-3xl animate-spin-slow" />
             <PhStar weight="fill" class="absolute bottom-12 right-8 text-yellow-300 text-3xl animate-spin-slow" />

             <div class="relative z-10 flex flex-col items-center">
                
                <div class="w-20 h-20 bg-red-500 rounded-full flex items-center justify-center border-[4px] border-white shadow-[0_6px_0_#b91c1c] mx-auto -mt-16 md:-mt-20 mb-6 transform -rotate-3 z-30">
                  <PhMapPin weight="fill" class="text-white text-4xl animate-bounce" />
                </div>

                <h2 class="font-pacifico text-4xl md:text-5xl text-red-500 mb-8 transform rotate-1">
                  ¿Dónde es la fiesta?
                </h2>

                <div class="w-full max-w-sm mx-auto mb-8 transform -rotate-2 hover:rotate-0 transition-all duration-300">
                  <div class="bg-white p-3 pb-6 md:pb-8 rounded-2xl shadow-[0_6px_0_#ca8a04] border-[4px] border-yellow-400">
                    <div class="w-full h-48 md:h-56 rounded-xl overflow-hidden bg-slate-100 border-2 border-slate-200 relative">
                      <img :src="datos.fotoLocal || '/assets/infantil/local-default.webp'" alt="Fachada del salón" class="w-full h-full object-cover hover:scale-110 transition-transform duration-700" />
                      
                      <div class="absolute top-2 left-2 bg-blue-500 text-white text-[10px] font-black uppercase px-3 py-1 rounded-full border-2 border-white shadow-sm">
                        Así se ve la SEDE
                      </div>
                    </div>
                  </div>
                </div>

                <div class="w-full max-w-md mx-auto mb-8">
                  
                  <p class="text-2xl md:text-3xl font-black text-blue-600 mb-2 leading-tight tracking-wide">
                    {{ datos.ubicacion.nombreLugar }}
                  </p>
                  
                  <p class="text-slate-600 font-bold text-lg md:text-xl leading-snug mb-5">
                    {{ datos.ubicacion.direccion }}
                  </p>

                  <div v-if="datos.ubicacion.referencia" class="bg-blue-50 rounded-2xl p-4 border-2 border-dashed border-blue-300 relative">
                    <div class="absolute -top-3 left-1/2 -translate-x-1/2 w-6 h-6 bg-red-500 rounded-full border-2 border-white shadow-sm"></div>
                    
                    <p class="text-red-500 text-[10px] font-black uppercase tracking-widest mb-1 mt-2">Referencia de llegada:</p>
                    <p class="text-blue-800 text-sm md:text-base font-bold leading-relaxed">
                      {{ datos.ubicacion.referencia }}
                    </p>
                  </div>
                  
                </div>

                <BotonAccion 
                  texto="¡VER EN EL MAPA!" 
                  :icono="PhMapPin" 
                  :url="datos.ubicacion.linkGps" 
                  color="bg-yellow-400 text-blue-700 font-black py-4 px-10 rounded-full border-[4px] border-white shadow-[0_6px_0_#ca8a04] hover:-translate-y-1 hover:shadow-[0_8px_0_#ca8a04] active:translate-y-2 active:shadow-none transition-all text-lg md:text-xl" 
                />
                
             </div>
          </div>
       </div>
    </section>

    <section v-if="esArcoiris && datos.agenda" class="py-16 px-4 bg-white">
        <div class="max-w-2xl mx-auto text-center">
            <h2 class="text-4xl font-black text-blue-600 font-pacifico mb-10">Agenda Mágica</h2>
            <CronogramaInfantil 
                :eventos="datos.agenda"
                colorPunto="bg-yellow-400 border-red-600" 
                colorCardBg="bg-blue-50 border-4 border-white shadow-lg"
                colorIcono="text-red-600"
                colorHora="text-blue-700 font-black"
            />
        </div>
    </section>

    <section v-if="esArcoiris && datos.galeria" class="py-20 px-4 bg-white relative overflow-hidden">
      
      <div class="absolute top-0 right-0 w-80 h-80 bg-sky-50 rounded-full blur-3xl opacity-60 translate-x-1/3 -translate-y-1/3 pointer-events-none"></div>
      <div class="absolute bottom-0 left-0 w-80 h-80 bg-teal-50 rounded-full blur-3xl opacity-60 -translate-x-1/3 translate-y-1/3 pointer-events-none"></div>
      
      <PhImages weight="duotone" class="absolute top-10 left-4 text-sky-200 text-6xl rotate-[-12deg] opacity-50 animate-pulse-slow" />
      <PhStar weight="fill" class="absolute bottom-20 right-4 text-yellow-300 text-5xl rotate-[12deg] opacity-50 animate-spin-slow" />

      <div class="max-w-6xl mx-auto text-center relative z-10">
        
        <div class="mb-16">
          <h2 class="text-4xl md:text-5xl font-black mb-2 font-pacifico text-sky-400 drop-shadow-sm">Mis Aventuras</h2>
          <div class="w-24 h-1.5 bg-sky-200 mx-auto rounded-full rotate-[-2deg]"></div>
          <p class="text-slate-400 mt-4 font-fredoka text-lg">¡Mira cuánto he crecido!</p>
        </div>

        <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-6 md:gap-12 px-2">
          <div 
            v-for="(foto, index) in fotosVisibles" 
            :key="index"
            class="group relative cursor-pointer"
            @click="abrirFoto(obtenerUrlFoto(foto))"
          >
            <div 
              class="bg-white p-3 pb-10 shadow-lg transition-all duration-300 transform group-hover:scale-105 group-hover:z-20 relative"
              :class="index % 2 === 0 ? 'rotate-[-2deg] hover:rotate-0' : 'rotate-[2deg] hover:rotate-0'"
            >
              <div 
                 class="absolute -top-3 left-1/2 -translate-x-1/2 w-24 h-8 bg-sky-200/40 backdrop-blur-sm z-10 shadow-sm"
                 :class="index % 2 === 0 ? 'rotate-[-2deg]' : 'rotate-[2deg]'"
              ></div>

              <div class="aspect-square w-full overflow-hidden bg-slate-100 border border-slate-100">
                <ImagenSegura 
                  :src="obtenerUrlFoto(foto)" 
                  clase="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
                />
              </div>

              <div v-if="obtenerDescFoto(foto)" class="absolute bottom-2 left-0 w-full text-center px-2">
                 <p class="font-pacifico text-sky-400 text-lg leading-none truncate opacity-80 group-hover:opacity-100 transition-opacity">
                   {{ obtenerDescFoto(foto) }}
                 </p>
              </div>

              <div class="absolute -bottom-4 -right-2 text-sky-400 opacity-0 group-hover:opacity-100 transition-all duration-300 transform translate-y-2 group-hover:translate-y-0">
                 <PhStar weight="fill" size="32" class="drop-shadow-md" />
              </div>

            </div>
          </div>
        </div>

        <div v-if="!esMagico && datos.galeria.length > 6" class="mt-12">
           <div class="inline-block relative group">
             <div class="absolute inset-0 bg-sky-200 rounded-full blur opacity-40 group-hover:opacity-60 transition-opacity"></div>
             <p class="relative bg-white text-sky-400 text-sm font-bold px-6 py-3 rounded-full border-2 border-sky-100 shadow-sm flex items-center gap-2">
               <PhImages weight="bold" />
               + {{ datos.galeria.length - 6 }} fotitos más en el Plan Mágico
             </p>
           </div>
        </div>

      </div>

      <transition name="fade">
        <div v-if="fotoEnGrande" class="fixed inset-0 z-[9999]">
          
          <div 
            class="absolute inset-0 bg-black/90 backdrop-blur-sm z-10" 
            @click="cerrarFoto"
          ></div>

          <button 
            @click="cerrarFoto"
            class="absolute top-6 right-6 md:top-10 md:right-10 w-12 h-12 md:w-16 md:h-16 bg-red-600 rounded-full flex items-center justify-center border-4 border-white shadow-[0_6px_0_#991b1b] transform hover:-translate-y-1 active:translate-y-1 active:shadow-none transition-all z-50 cursor-pointer"
          >
            <PhX weight="bold" class="text-white text-2xl md:text-3xl" />
          </button>

          <div class="absolute inset-0 flex items-center justify-center p-4 z-40 pointer-events-none">
            
            <div class="bg-white p-2 md:p-4 rounded-xl border-[4px] md:border-[8px] border-yellow-400 shadow-[0_0_50px_rgba(250,204,21,0.3)] animate-fade-in-up pointer-events-auto">
              <img 
                :src="fotoEnGrande" 
                alt="Foto ampliada" 
                class="max-w-full max-h-[80vh] object-contain rounded-md" 
              />
            </div>

          </div>

        </div>
      </transition>

    </section>

    <section class="py-24 md:py-32 px-4 bg-yellow-400 relative overflow-hidden border-y-[8px] border-white z-0">
      
      <div class="absolute inset-0 opacity-20 pointer-events-none" 
           style="background-image: radial-gradient(#ffffff 4px, transparent 4px); background-size: 30px 30px;">
      </div>

      <div v-if="datos.regalos" class="max-w-4xl mx-auto space-y-20 relative z-10">
        
        <div class="relative max-w-lg mx-auto mt-20 md:mt-24">
           
           <img 
             src="/assets/infantil/plim plim saludando.webp" 
             alt="Plim Plim Saludando" 
             class="absolute -bottom-12 -left-8 md:-bottom-20 md:-left-16 w-40 md:w-56 z-20 animate-float-slow drop-shadow-xl transform -rotate-3" 
           />

           <div class="absolute -top-14 left-1/2 -translate-x-1/2 z-20">
              <div class="bg-blue-600 p-4 rounded-full border-4 border-white shadow-[0_6px_0_#1e3a8a]">
                 <PhGift weight="fill" class="text-yellow-300 text-5xl animate-wiggle" />
              </div>
           </div>

           <div class="bg-white rounded-[3rem] p-8 md:p-12 text-center shadow-[0_15px_30px_rgba(0,0,0,0.15)] border-[6px] border-blue-600 relative overflow-hidden z-10">
             
             <div class="absolute top-0 left-0 w-full h-full opacity-5 bg-[repeating-linear-gradient(45deg,transparent,transparent_20px,#1d4ed8_20px,#1d4ed8_40px)] pointer-events-none"></div>

             <div class="relative z-10 flex flex-col items-center">
               
               <h3 class="text-4xl md:text-5xl font-bold text-red-600 mb-6 font-pacifico drop-shadow-[2px_2px_0_#000] transform rotate-1">
                 Mesa de Regalos
               </h3>
               
               <p class="text-blue-800 text-base md:text-xl mb-10 leading-relaxed font-black px-4 max-w-md mx-auto">
                 El mejor regalo es tu presencia ✨<br>
                 <span class="text-slate-500 font-bold mt-2 block">Pero si deseas tener un detalle, aquí hay algunas opciones mágicas.</span>
               </p>

               <button 
                 @click="modalRegalosOpen = true"
                 class="w-full md:w-auto px-12 py-5 rounded-full font-black text-xl text-white shadow-[0_8px_0_#991b1b] transform transition-all duration-300 active:translate-y-2 active:shadow-none hover:-translate-y-1 bg-red-500 border-4 border-white flex items-center justify-center gap-3 group mx-auto"
               >
                 <PhGift weight="fill" class="group-hover:rotate-12 transition-transform text-yellow-300 text-2xl" />
                 VER OPCIONES
               </button>
             </div>
           </div>
           
           <div class="w-4/5 h-6 bg-black/10 mx-auto rounded-[100%] blur-xl mt-6 relative z-0"></div>

        </div>

      </div>
    </section>

    <footer class="bg-blue-600 pt-20 pb-12 px-4 text-center relative z-20 overflow-hidden mt-10 rounded-t-[4rem] border-t-[8px] border-white shadow-[0_-10px_30px_rgba(0,0,0,0.15)]">

      <PhStar weight="fill" class="absolute top-10 left-[10%] text-yellow-300 text-5xl animate-pulse-slow opacity-80" />
      <PhStar weight="fill" class="absolute top-32 right-[8%] text-yellow-300 text-6xl animate-spin-slow opacity-60" />
      <PhSparkle weight="fill" class="absolute bottom-32 left-[15%] text-white text-5xl opacity-30" />

      <div class="max-w-md mx-auto relative z-10 flex flex-col items-center">
        
        <h3 class="text-4xl md:text-5xl font-black mb-2 font-pacifico text-white drop-shadow-[2px_2px_0px_#1d4ed8]">
          ¡Nos vemos este Sábado!
        </h3>
        <p class="text-blue-200 text-lg md:text-xl font-fredoka font-bold mb-12">
          Nos divertiremos un montón
        </p>

        <div class="bg-white w-full rounded-[2.5rem] p-8 border-[6px] border-yellow-400 shadow-[0_12px_0_#ca8a04] relative transform hover:-translate-y-1 transition-transform duration-300">
          
          <div class="absolute -top-5 left-1/2 -translate-x-1/2 bg-red-500 text-white font-black uppercase tracking-widest text-xs px-6 py-2 rounded-full border-4 border-white shadow-md flex items-center gap-2 whitespace-nowrap">
            <PhHeart weight="fill" class="text-yellow-300 text-lg" />
          </div>

          <p class="text-slate-600 text-base md:text-lg font-fredoka font-bold mb-8 mt-4 leading-relaxed">
            ¡Confirma tu participación para que preparemos tu sorpresa! ☺️🎁
          </p>

          <BotonAccion 
            texto="¡CONFIRMO MI ASISTENCIA!" 
            :icono="PhWhatsappLogo" 
            :url="`https://wa.me/${datos.contacto.whatsapp}?text=${encodeURIComponent('¡Hola! 🎈 Quiero confirmar mi asistencia al cumpleaños de ' + datos.nombre + '. \nCantidad de personas: ')}`" 
            color="bg-green-500 text-white w-full justify-center rounded-2xl shadow-[0_8px_0_#166534] hover:shadow-[0_10px_0_#166534] active:translate-y-2 active:shadow-none font-black py-4 text-xl border-[3px] border-green-400 transition-all" 
          />
        </div>

        <div class="mt-16 flex flex-col items-center">
           <p class="text-2xl font-black text-yellow-300 mb-8 font-pacifico tracking-wider drop-shadow-md">
             Con cariño, {{ datos.nombre }} ❤️
           </p>
           
           <a href="#" class="inline-flex items-center gap-2 text-[10px] text-blue-200 opacity-70 hover:opacity-100 transition-opacity bg-blue-900/40 px-6 py-3 rounded-full backdrop-blur-sm">
             <span class="font-fredoka">Hecho con magia por</span>
             <span class="font-black uppercase tracking-widest text-white">Yupa Studio</span>
             <PhSparkle weight="fill" class="text-yellow-300" />
           </a>
        </div>

      </div>
    </footer>

    <ReproductorMusica v-if="datos.musica" :songUrl="datos.musica" colorBoton="bg-red-600" colorIcono="text-white" />
    <ModalRegalosInfantil :isOpen="modalRegalosOpen" :listaRegalos="datos.regalos || []" @close="modalRegalosOpen = false" />
    
    <Transition name="fade">
      <div v-if="fotoEnGrande" class="fixed inset-0 z-[100] bg-black/95 flex items-center justify-center p-4" @click="cerrarFoto">
        <img :src="fotoEnGrande" class="max-w-full max-h-[90vh] border-8 border-white" />
      </div>
    </Transition>

    <DemoSwitcherInfantil v-if="datos.esDemo" @cambioPlan="actualizarPlan" />

    <div v-if="esAdmin && esMagico" class="fixed bottom-24 left-4 z-[90]">
       <button 
         @click="showGenerador = true"
         class="bg-slate-900 text-white px-4 py-3 rounded-full shadow-2xl shadow-indigo-500/50 flex items-center gap-3 border-2 border-indigo-400 hover:scale-105 transition-transform group"
       >
          <div class="bg-indigo-500 rounded-full p-1 group-hover:animate-spin-slow">
             <PhMagicWand weight="fill" />
          </div>
          <div class="text-left leading-none pr-2">
             <p class="text-[9px] text-indigo-300 font-bold uppercase tracking-wider">Modo Anfitrión</p>
             <p class="text-sm font-bold">Crear Invitación</p>
          </div>
       </button>
    </div>

    <ModalGeneradorLinks 
       :isOpen="showGenerador"
       :urlBase="urlActual"
       :nombreFestejado="datos.nombre"
       
       tipoEvento="infantil" 
       colorHeader="bg-gradient-to-r from-sky-400 to-blue-600" 
       @close="showGenerador = false"
    />
  </div>


</template>

<style scoped>
/* FUENTES */
.font-fredoka { font-family: 'Fredoka', sans-serif; }
.font-pacifico { font-family: 'Pacifico', cursive; }


/* Animación del arcoíris en Bucle (Soporte para navegadores nativos y Xiaomi) */
.animate-rainbow-loop {
  animation: rainbowLoop 6s ease-in-out infinite; 
  /* Forzar aceleración 3D para evitar parpadeos */
  transform: translateZ(0);
  -webkit-transform: translateZ(0);
}

@keyframes rainbowLoop {
  0% {
    -webkit-clip-path: inset(0 100% 0 0);
    clip-path: inset(0 100% 0 0); 
    opacity: 0;
  }
  5% {
    opacity: 0.9; 
  }
  16.6% {
    -webkit-clip-path: inset(0 0 0 0);
    clip-path: inset(0 0 0 0); 
    opacity: 0.9;
  }
  50% {
    -webkit-clip-path: inset(0 0 0 0);
    clip-path: inset(0 0 0 0);
    opacity: 0; 
  }
  100% {
    -webkit-clip-path: inset(0 0 0 0);
    clip-path: inset(0 0 0 0);
    opacity: 0;
  }
}

/* GLOBOS */
@keyframes balloonRise1 {
  0% { transform: translateY(0) translateX(0) rotate(0deg); opacity: 1; }
  50% { transform: translateY(-50vh) translateX(20px) rotate(5deg); }
  100% { transform: translateY(-120vh) translateX(-10px) rotate(-5deg); opacity: 0; }
}
.animate-balloon-rise-1 { animation: balloonRise1 8s ease-in infinite; }

@keyframes balloonRise2 {
  0% { transform: translateY(0) translateX(0) rotate(0deg); opacity: 1; }
  50% { transform: translateY(-60vh) translateX(-30px) rotate(-5deg); }
  100% { transform: translateY(-130vh) translateX(10px) rotate(5deg); opacity: 0; }
}
.animate-balloon-rise-2 { animation: balloonRise2 12s ease-in infinite 1s; }

@keyframes balloonRise3 {
  0% { transform: translateY(0) translateX(0); opacity: 0.9; }
  100% { transform: translateY(-110vh) translateX(10px); opacity: 0; }
}
.animate-balloon-rise-3 { animation: balloonRise3 7s linear infinite 0.5s; }

/* PATRÓN DE LUNARES (Fondo Amarillo Suave) */
.bg-puntos-plim {
  /* Cambiamos el #FFD700 intenso por este amarillo pastel/crema */
  background-color: #FFF280; 
  background-image: 
    radial-gradient(#ffffff 25%, transparent 26%),
    radial-gradient(#ffffff 25%, transparent 26%);
  background-size: 60px 60px;
  background-position: 0 0, 30px 30px; 
}
</style>


<style>
/* SCROLLBAR TEMÁTICO PLIM PLIM (Rojo y Amarillo) */
body.scroll-plim-plim::-webkit-scrollbar { width: 12px; }
body.scroll-plim-plim::-webkit-scrollbar-track { background: #eff6ff; } /* Fondo azul muy clarito */
body.scroll-plim-plim::-webkit-scrollbar-thumb { 
  background-color: #ef4444; /* Rojo Plim Plim */
  border-radius: 10px; 
  border: 3px solid #facc15; /* Borde Amarillo */
}
</style>

