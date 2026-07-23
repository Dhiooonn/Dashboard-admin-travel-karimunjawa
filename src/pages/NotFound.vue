<script setup lang="ts">
import { useRouter } from "vue-router";
import { Compass, ArrowLeft, Home, HelpCircle } from "lucide-vue-next";
import { Button } from "@/components/ui/button";

const router = useRouter();

const goBack = () => {
  if (window.history.length > 1) {
    router.back();
  } else {
    router.push("/dashboard");
  }
};
</script>

<template>
  <div
    class="min-h-screen bg-slate-900 text-white flex items-center justify-center p-6 relative overflow-hidden font-sans"
  >
    <!-- Decorative background glow gradients -->
    <div
      class="absolute top-1/4 left-1/2 -translate-x-1/2 -translate-y-1/2 w-96 h-96 bg-indigo-600/30 rounded-full blur-3xl pointer-events-none"
    ></div>
    <div
      class="absolute bottom-1/4 left-1/3 w-80 h-80 bg-teal-500/20 rounded-full blur-3xl pointer-events-none"
    ></div>

    <div
      class="relative z-10 max-w-lg w-full text-center space-y-8 bg-slate-800/60 backdrop-blur-xl p-8 sm:p-12 rounded-3xl border border-slate-700/50 shadow-2xl"
    >
      <!-- Icon badge -->
      <div class="inline-flex items-center justify-center relative">
        <div class="absolute inset-0 bg-indigo-500/20 rounded-full blur-xl animate-pulse"></div>
        <div
          class="w-24 h-24 rounded-full bg-gradient-to-tr from-indigo-600 to-teal-400 p-[2px] shadow-lg"
        >
          <div class="w-full h-full bg-slate-900 rounded-full flex items-center justify-center">
            <Compass class="w-12 h-12 text-teal-400 animate-spin-slow" />
          </div>
        </div>
      </div>

      <!-- Text Header -->
      <div class="space-y-3">
        <div class="inline-block px-3 py-1 bg-indigo-500/10 border border-indigo-500/20 rounded-full text-indigo-300 text-xs font-semibold uppercase tracking-widest">
          Error 404
        </div>
        <h1 class="text-4xl sm:text-5xl font-extrabold tracking-tight bg-gradient-to-r from-white via-slate-100 to-slate-400 bg-clip-text text-transparent">
          Halaman Tidak Ditemukan
        </h1>
        <p class="text-slate-400 text-sm sm:text-base leading-relaxed max-w-md mx-auto">
          Maaf, halaman yang Anda tuju belum dibuat atau alamat URL yang Anda masukkan salah.
        </p>
      </div>

      <!-- Action Buttons -->
      <div class="flex flex-col sm:flex-row items-center justify-center gap-3 pt-2">
        <Button
          variant="outline"
          class="w-full sm:w-auto bg-slate-800 hover:bg-slate-700 text-slate-200 border-slate-700 gap-2 h-11 px-6 text-sm font-medium transition-all duration-200 hover:scale-105"
          @click="goBack"
        >
          <ArrowLeft class="w-4 h-4" />
          Kembali
        </Button>

        <Button
          class="w-full sm:w-auto bg-gradient-to-r from-indigo-600 to-teal-500 hover:from-indigo-500 hover:to-teal-400 text-white gap-2 h-11 px-6 text-sm font-semibold shadow-lg shadow-indigo-500/25 transition-all duration-200 hover:scale-105"
          @click="router.push('/dashboard')"
        >
          <Home class="w-4 h-4" />
          Ke Dashboard
        </Button>
      </div>

      <!-- Quick Nav Links -->
      <div class="pt-6 border-t border-slate-700/50">
        <p class="text-xs text-slate-400 mb-3 font-medium">Atau navigasi cepat ke:</p>
        <div class="flex flex-wrap items-center justify-center gap-2 text-xs">
          <button
            @click="router.push('/bookings')"
            class="px-3 py-1.5 rounded-lg bg-slate-700/40 hover:bg-slate-700 text-slate-300 transition"
          >
            Bookings
          </button>
          <button
            @click="router.push('/destinations')"
            class="px-3 py-1.5 rounded-lg bg-slate-700/40 hover:bg-slate-700 text-slate-300 transition"
          >
            Destinasi
          </button>
          <button
            @click="router.push('/support')"
            class="px-3 py-1.5 rounded-lg bg-slate-700/40 hover:bg-slate-700 text-slate-300 transition inline-flex items-center gap-1"
          >
            <HelpCircle class="w-3 h-3" />
            Pusat Bantuan
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
@keyframes spinSlow {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}
.animate-spin-slow {
  animation: spinSlow 20s linear infinite;
}
</style>
