<script setup lang="ts">
import { ref } from "vue";
import { useAppToast } from "@/composables/useAppToast";
import {
  User,
  Mail,
  Shield,
  KeyRound,
  Calendar,
  Save,
  Camera,
  Activity,
  CheckCircle2,
} from "lucide-vue-next";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardHeader, CardTitle, CardDescription, CardContent } from "@/components/ui/card";
import { Avatar, AvatarFallback } from "@/components/ui/avatar";
import { Badge } from "@/components/ui/badge";

const { successToast, errorToast } = useAppToast();

const profile = ref({
  name: "Admin Utama",
  email: "admin@karimunjawatravel.com",
  role: "Super Administrator",
  phone: "+62 812-3456-7890",
  joinedDate: "15 Jan 2024",
});

const passwordForm = ref({
  currentPassword: "",
  newPassword: "",
  confirmPassword: "",
});

const isUpdatingProfile = ref(false);
const isUpdatingPassword = ref(false);

const handleUpdateProfile = () => {
  isUpdatingProfile.value = true;
  setTimeout(() => {
    isUpdatingProfile.value = false;
    successToast(
      "Profil Diperbarui",
      "Informasi profil Anda berhasil disimpan."
    );
  }, 600);
};

const handleUpdatePassword = () => {
  if (!passwordForm.value.currentPassword || !passwordForm.value.newPassword) {
    errorToast(
      "Password Kosong",
      "Isi password saat ini dan password baru Anda."
    );
    return;
  }

  if (passwordForm.value.newPassword !== passwordForm.value.confirmPassword) {
    errorToast(
      "Password Tidak Cocok",
      "Password baru dan konfirmasi password tidak sama."
    );
    return;
  }

  isUpdatingPassword.value = true;
  setTimeout(() => {
    isUpdatingPassword.value = false;
    passwordForm.value.currentPassword = "";
    passwordForm.value.newPassword = "";
    passwordForm.value.confirmPassword = "";

    successToast(
      "Password Berhasil Diubah",
      "Gunakan password baru Anda untuk login berikutnya."
    );
  }, 700);
};
</script>

<template>
  <div class="space-y-8">
    <!-- Top Profile Card Banner -->
    <div
      class="relative bg-gradient-to-r from-slate-900 via-indigo-900 to-slate-900 rounded-3xl p-6 sm:p-8 text-white shadow-xl flex flex-col md:flex-row items-center md:items-start gap-6"
    >
      <div class="relative group">
        <Avatar class="h-24 w-24 border-4 border-white/20 shadow-2xl ring-4 ring-indigo-500/30">
          <AvatarFallback class="bg-gradient-to-tr from-indigo-500 to-teal-400 text-white text-2xl font-bold">
            AU
          </AvatarFallback>
        </Avatar>
        <button
          class="absolute bottom-0 right-0 p-2 bg-indigo-600 hover:bg-indigo-500 rounded-full text-white shadow-lg transition"
          title="Ubah Foto Profil"
        >
          <Camera class="w-4 h-4" />
        </button>
      </div>

      <div class="space-y-2 text-center md:text-left flex-1">
        <div class="flex flex-wrap items-center justify-center md:justify-start gap-2">
          <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight">
            {{ profile.name }}
          </h1>
          <Badge class="bg-emerald-500/20 text-emerald-300 border-emerald-500/30 font-medium">
            <CheckCircle2 class="w-3 h-3 mr-1" /> Verified Admin
          </Badge>
        </div>

        <p class="text-indigo-200 text-sm flex items-center justify-center md:justify-start gap-2">
          <Mail class="w-4 h-4 text-indigo-400" /> {{ profile.email }}
        </p>

        <div class="pt-2 flex flex-wrap items-center justify-center md:justify-start gap-4 text-xs text-slate-300">
          <span class="inline-flex items-center gap-1.5 bg-white/10 px-3 py-1 rounded-full backdrop-blur-md">
            <Shield class="w-3.5 h-3.5 text-teal-300" /> {{ profile.role }}
          </span>
          <span class="inline-flex items-center gap-1.5 bg-white/10 px-3 py-1 rounded-full backdrop-blur-md">
            <Calendar class="w-3.5 h-3.5 text-indigo-300" /> Bergabung sejak {{ profile.joinedDate }}
          </span>
        </div>
      </div>
    </div>

    <!-- Form Section Grid -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
      <!-- Left 2 Cols: Personal Info Form -->
      <div class="lg:col-span-2 space-y-6">
        <Card class="shadow-sm">
          <CardHeader>
            <CardTitle class="flex items-center gap-2 text-lg font-bold">
              <User class="w-5 h-5 text-indigo-600" />
              Informasi Pribadi
            </CardTitle>
            <CardDescription>
              Perbarui rincian identitas dan kontak akun admin Anda.
            </CardDescription>
          </CardHeader>

          <CardContent class="space-y-4">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="space-y-2">
                <label class="text-sm font-medium text-gray-700">Nama Lengkap</label>
                <Input v-model="profile.name" />
              </div>

              <div class="space-y-2">
                <label class="text-sm font-medium text-gray-700">Email Akun</label>
                <Input v-model="profile.email" type="email" />
              </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="space-y-2">
                <label class="text-sm font-medium text-gray-700">Nomor Telepon</label>
                <Input v-model="profile.phone" />
              </div>

              <div class="space-y-2">
                <label class="text-sm font-medium text-gray-700">Peran Sistem</label>
                <Input v-model="profile.role" disabled class="bg-gray-100 text-gray-500 cursor-not-allowed" />
              </div>
            </div>

            <div class="pt-3 flex justify-end">
              <Button
                @click="handleUpdateProfile"
                :disabled="isUpdatingProfile"
                class="bg-indigo-600 hover:bg-indigo-500 text-white font-semibold gap-2 shadow-md"
              >
                <Save class="w-4 h-4" />
                {{ isUpdatingProfile ? "Menyimpan..." : "Simpan Profil" }}
              </Button>
            </div>
          </CardContent>
        </Card>

        <!-- Update Password Form -->
        <Card class="shadow-sm">
          <CardHeader>
            <CardTitle class="flex items-center gap-2 text-lg font-bold">
              <KeyRound class="w-5 h-5 text-indigo-600" />
              Ubah Password
            </CardTitle>
            <CardDescription>
              Pastikan password baru Anda kuat dan mengandung minimal 8 karakter.
            </CardDescription>
          </CardHeader>

          <CardContent class="space-y-4">
            <div class="space-y-2">
              <label class="text-sm font-medium text-gray-700">Password Saat Ini</label>
              <Input
                v-model="passwordForm.currentPassword"
                type="password"
                placeholder="••••••••"
              />
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="space-y-2">
                <label class="text-sm font-medium text-gray-700">Password Baru</label>
                <Input
                  v-model="passwordForm.newPassword"
                  type="password"
                  placeholder="••••••••"
                />
              </div>

              <div class="space-y-2">
                <label class="text-sm font-medium text-gray-700">Konfirmasi Password Baru</label>
                <Input
                  v-model="passwordForm.confirmPassword"
                  type="password"
                  placeholder="••••••••"
                />
              </div>
            </div>

            <div class="pt-3 flex justify-end">
              <Button
                @click="handleUpdatePassword"
                :disabled="isUpdatingPassword"
                variant="outline"
                class="border-indigo-600 text-indigo-600 hover:bg-indigo-50 font-semibold gap-2"
              >
                <KeyRound class="w-4 h-4" />
                {{ isUpdatingPassword ? "Memproses..." : "Perbarui Password" }}
              </Button>
            </div>
          </CardContent>
        </Card>
      </div>

      <!-- Right 1 Col: Recent Activity Timeline -->
      <div>
        <Card class="shadow-sm">
          <CardHeader>
            <CardTitle class="flex items-center gap-2 text-base font-bold">
              <Activity class="w-5 h-5 text-teal-600" />
              Aktivitas Terakhir
            </CardTitle>
            <CardDescription>Riwayat login & perubahan akun</CardDescription>
          </CardHeader>
          <CardContent class="space-y-4">
            <div class="relative pl-6 border-l-2 border-indigo-100 space-y-6">
              <div class="relative">
                <div class="absolute -left-[31px] top-0 w-4 h-4 rounded-full bg-indigo-600 border-2 border-white ring-2 ring-indigo-100"></div>
                <p class="text-xs text-gray-400">Hari ini, 08:30 WIB</p>
                <p class="text-sm font-semibold text-gray-800">Login Berhasil</p>
                <p class="text-xs text-gray-500">Chrome di Linux (IP: 180.252.xx.xx)</p>
              </div>

              <div class="relative">
                <div class="absolute -left-[31px] top-0 w-4 h-4 rounded-full bg-teal-500 border-2 border-white ring-2 ring-teal-100"></div>
                <p class="text-xs text-gray-400">Kemarin, 16:45 WIB</p>
                <p class="text-sm font-semibold text-gray-800">Pembaruan Data Destinasi</p>
                <p class="text-xs text-gray-500">Menambahkan paket Karimunjawa Resort</p>
              </div>

              <div class="relative">
                <div class="absolute -left-[31px] top-0 w-4 h-4 rounded-full bg-amber-500 border-2 border-white ring-2 ring-amber-100"></div>
                <p class="text-xs text-gray-400">22 Juli 2026, 14:10 WIB</p>
                <p class="text-sm font-semibold text-gray-800">Perubahan Pengaturan System</p>
                <p class="text-xs text-gray-500">Memperbarui preferensi email alerts</p>
              </div>
            </div>
          </CardContent>
        </Card>
      </div>
    </div>
  </div>
</template>
