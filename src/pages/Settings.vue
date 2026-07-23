<script setup lang="ts">
import { ref } from "vue";
import { useAppToast } from "@/composables/useAppToast";
import {
  Sliders,
  Bell,
  Lock,
  Globe,
  Database,
  Save,
  CheckCircle2,
} from "lucide-vue-next";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardHeader, CardTitle, CardDescription, CardContent, CardFooter } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";

const { successToast } = useAppToast();

const activeTab = ref("general");
const isSaving = ref(false);

// Form States
const generalForm = ref({
  agencyName: "Karimunjawa Travel Admin",
  supportEmail: "info@karimunjawatravel.com",
  phoneNumber: "+62 812-3456-7890",
  currency: "IDR",
  timezone: "Asia/Jakarta",
});

const notificationSettings = ref({
  emailBookingAlerts: true,
  smsBookingAlerts: false,
  paymentConfirmation: true,
  weeklyReport: true,
});

const securityForm = ref({
  twoFactorAuth: false,
  sessionTimeoutMinutes: 30,
});

const handleSave = () => {
  isSaving.value = true;
  setTimeout(() => {
    isSaving.value = false;
    successToast(
      "Pengaturan Disimpan",
      "Perubahan konfigurasi sistem berhasil diperbarui."
    );
  }, 600);
};
</script>

<template>
  <div class="space-y-6">
    <!-- Header banner -->
    <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 bg-gradient-to-r from-slate-900 via-indigo-950 to-slate-900 p-6 rounded-2xl text-white shadow-xl">
      <div class="space-y-1">
        <div class="flex items-center gap-2">
          <Badge class="bg-indigo-500/20 text-indigo-300 border-indigo-500/30">System Settings</Badge>
        </div>
        <h2 class="text-2xl font-bold tracking-tight">Pengaturan Sistem</h2>
        <p class="text-slate-300 text-sm">Kelola konfigurasi agen perjalanan, preferensi notifikasi, dan keamanan sistem.</p>
      </div>

      <Button
        @click="handleSave"
        :disabled="isSaving"
        class="bg-indigo-600 hover:bg-indigo-500 text-white gap-2 font-semibold shadow-lg shadow-indigo-600/30 shrink-0"
      >
        <Save class="w-4 h-4" />
        {{ isSaving ? "Menyimpan..." : "Simpan Perubahan" }}
      </Button>
    </div>

    <!-- Navigation Tabs -->
    <div class="flex items-center border-b border-gray-200 overflow-x-auto gap-2">
      <button
        @click="activeTab = 'general'"
        :class="[
          'flex items-center gap-2 px-4 py-3 text-sm font-medium border-b-2 transition whitespace-nowrap',
          activeTab === 'general'
            ? 'border-indigo-600 text-indigo-600 font-semibold'
            : 'border-transparent text-gray-500 hover:text-gray-700',
        ]"
      >
        <Sliders class="w-4 h-4" />
        Umum
      </button>

      <button
        @click="activeTab = 'notifications'"
        :class="[
          'flex items-center gap-2 px-4 py-3 text-sm font-medium border-b-2 transition whitespace-nowrap',
          activeTab === 'notifications'
            ? 'border-indigo-600 text-indigo-600 font-semibold'
            : 'border-transparent text-gray-500 hover:text-gray-700',
        ]"
      >
        <Bell class="w-4 h-4" />
        Notifikasi
      </button>

      <button
        @click="activeTab = 'security'"
        :class="[
          'flex items-center gap-2 px-4 py-3 text-sm font-medium border-b-2 transition whitespace-nowrap',
          activeTab === 'security'
            ? 'border-indigo-600 text-indigo-600 font-semibold'
            : 'border-transparent text-gray-500 hover:text-gray-700',
        ]"
      >
        <Lock class="w-4 h-4" />
        Keamanan
      </button>
    </div>

    <!-- TAB 1: General Settings -->
    <div v-if="activeTab === 'general'" class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <Card class="lg:col-span-2 shadow-sm">
        <CardHeader>
          <CardTitle class="flex items-center gap-2">
            <Globe class="w-5 h-5 text-indigo-600" />
            Informasi Agen Travel
          </CardTitle>
          <CardDescription>
            Informasi ini akan tercantum pada bukti pemesanan dan invoice pelanggan.
          </CardDescription>
        </CardHeader>
        <CardContent class="space-y-4">
          <div class="space-y-2">
            <label class="text-sm font-medium text-gray-700">Nama Agensi</label>
            <Input v-model="generalForm.agencyName" placeholder="Nama agensi travel" />
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="space-y-2">
              <label class="text-sm font-medium text-gray-700">Email Dukungan</label>
              <Input v-model="generalForm.supportEmail" type="email" />
            </div>

            <div class="space-y-2">
              <label class="text-sm font-medium text-gray-700">Nomor Telepon</label>
              <Input v-model="generalForm.phoneNumber" />
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="space-y-2">
              <label class="text-sm font-medium text-gray-700">Mata Uang Utama</label>
              <Input v-model="generalForm.currency" />
            </div>

            <div class="space-y-2">
              <label class="text-sm font-medium text-gray-700">Zona Waktu</label>
              <Input v-model="generalForm.timezone" />
            </div>
          </div>
        </CardContent>
      </Card>

      <Card class="shadow-sm">
        <CardHeader>
          <CardTitle class="flex items-center gap-2">
            <Database class="w-5 h-5 text-teal-600" />
            Status Database
          </CardTitle>
          <CardDescription>Mode operasional & data mock</CardDescription>
        </CardHeader>
        <CardContent class="space-y-4">
          <div class="p-4 bg-teal-50 border border-teal-200 rounded-xl space-y-2">
            <div class="flex items-center gap-2 text-teal-900 font-semibold text-sm">
              <CheckCircle2 class="w-4 h-4 text-teal-600" />
              Mode Frontend Standalone
            </div>
            <p class="text-xs text-teal-700 leading-relaxed">
              Aplikasi berjalan dalam mode frontend mandiri menggunakan dataset lokal yang responsif dan cepat.
            </p>
          </div>

          <div class="space-y-2 text-xs text-gray-500">
            <div class="flex justify-between py-1 border-b">
              <span>Versi Frontend</span>
              <span class="font-mono text-gray-800">v1.0.0</span>
            </div>
            <div class="flex justify-between py-1 border-b">
              <span>Framework</span>
              <span class="font-semibold text-gray-800">Vue 3 + Vite</span>
            </div>
            <div class="flex justify-between py-1">
              <span>Styling</span>
              <span class="font-semibold text-gray-800">Tailwind CSS</span>
            </div>
          </div>
        </CardContent>
      </Card>
    </div>

    <!-- TAB 2: Notifications -->
    <div v-else-if="activeTab === 'notifications'" class="space-y-6">
      <Card class="shadow-sm">
        <CardHeader>
          <CardTitle class="flex items-center gap-2">
            <Bell class="w-5 h-5 text-indigo-600" />
            Preferensi Notifikasi
          </CardTitle>
          <CardDescription>Atur kapan dan bagaimana sistem mengirimkan pemberitahuan.</CardDescription>
        </CardHeader>
        <CardContent class="space-y-6">
          <div class="flex items-center justify-between p-4 bg-gray-50 rounded-xl">
            <div>
              <p class="text-sm font-semibold text-gray-900">Email Alerts Pemesanan Baru</p>
              <p class="text-xs text-gray-500">Kirim email pemberitahuan setiap ada booking baru masuk.</p>
            </div>
            <input
              type="checkbox"
              v-model="notificationSettings.emailBookingAlerts"
              class="w-5 h-5 rounded text-indigo-600 focus:ring-indigo-500 cursor-pointer"
            />
          </div>

          <div class="flex items-center justify-between p-4 bg-gray-50 rounded-xl">
            <div>
              <p class="text-sm font-semibold text-gray-900">SMS Alerts Pemesanan Baru</p>
              <p class="text-xs text-gray-500">Kirim SMS instan ke admin saat ada transaksi baru.</p>
            </div>
            <input
              type="checkbox"
              v-model="notificationSettings.smsBookingAlerts"
              class="w-5 h-5 rounded text-indigo-600 focus:ring-indigo-500 cursor-pointer"
            />
          </div>

          <div class="flex items-center justify-between p-4 bg-gray-50 rounded-xl">
            <div>
              <p class="text-sm font-semibold text-gray-900">Konfirmasi Pembayaran Otomatis</p>
              <p class="text-xs text-gray-500">Kirim email bukti pembayaran otomatis ke pelanggan.</p>
            </div>
            <input
              type="checkbox"
              v-model="notificationSettings.paymentConfirmation"
              class="w-5 h-5 rounded text-indigo-600 focus:ring-indigo-500 cursor-pointer"
            />
          </div>
        </CardContent>
      </Card>
    </div>

    <!-- TAB 3: Security -->
    <div v-else-if="activeTab === 'security'" class="space-y-6">
      <Card class="shadow-sm">
        <CardHeader>
          <CardTitle class="flex items-center gap-2">
            <Lock class="w-5 h-5 text-indigo-600" />
            Keamanan Akun & Sesi
          </CardTitle>
          <CardDescription>Kelola autentikasi dan durasi aktif sesi admin.</CardDescription>
        </CardHeader>
        <CardContent class="space-y-4">
          <div class="flex items-center justify-between p-4 bg-gray-50 rounded-xl">
            <div>
              <p class="text-sm font-semibold text-gray-900">Autentikasi Dua-Faktor (2FA)</p>
              <p class="text-xs text-gray-500">Tambahkan lapisan keamanan ekstra dengan kode OTP.</p>
            </div>
            <input
              type="checkbox"
              v-model="securityForm.twoFactorAuth"
              class="w-5 h-5 rounded text-indigo-600 focus:ring-indigo-500 cursor-pointer"
            />
          </div>

          <div class="space-y-2 pt-2">
            <label class="text-sm font-medium text-gray-700">Waktu Batas Sesi Otomatis (Menit)</label>
            <Input v-model="securityForm.sessionTimeoutMinutes" type="number" class="max-w-xs" />
          </div>
        </CardContent>
      </Card>
    </div>
  </div>
</template>
