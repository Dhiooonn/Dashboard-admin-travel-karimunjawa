<script setup lang="ts">
import { ref, computed } from "vue";
import { useAppToast } from "@/composables/useAppToast";
import {
  HelpCircle,
  MessageCircle,
  Mail,
  PhoneCall,
  Search,
  ChevronDown,
  Send,
  LifeBuoy,
} from "lucide-vue-next";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Card, CardHeader, CardTitle, CardDescription, CardContent } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";

const { successToast, errorToast } = useAppToast();
const searchQuery = ref("");
const openFaqId = ref<number | null>(1);

// Ticket Form
const ticketForm = ref({
  subject: "",
  category: "booking",
  message: "",
});
const isSubmitting = ref(false);

const faqs = [
  {
    id: 1,
    question: "Bagaimana cara mengubah tanggal jadwal pemesanan pelanggan?",
    answer:
      "Buka menu Bookings, cari transaksi pelanggan yang bersangkutan, klik aksi Edit atau Detail, lalu perbarui tanggal Check-in dan Check-out kemudian simpan.",
  },
  {
    id: 2,
    question: "Apakah sistem mendukung pembatalan dan refund otomatis?",
    answer:
      "Status transaksi dapat diubah ke Cancelled di halaman Bookings. Catatan pengembalian dana dapat dipantau di halaman Payments.",
  },
  {
    id: 3,
    question: "Bagaimana cara menambah destinasi atau paket wisata baru?",
    answer:
      "Navigasi ke menu Destinations & Packages, klik tombol '+ Add Destination' di sudut kanan atas, isi detail paket serta harga, lalu simpan.",
  },
  {
    id: 4,
    question: "Bagaimana cara mencetak laporan transaksi keuangan bulanan?",
    answer:
      "Buka halaman Analytics atau Payments, pilih rentang tanggal yang diinginkan lalu gunakan opsi Export data untuk mengunduh laporan.",
  },
];

const filteredFaqs = computed(() => {
  if (!searchQuery.value.trim()) return faqs;
  const q = searchQuery.value.toLowerCase();
  return faqs.filter(
    (item) =>
      item.question.toLowerCase().includes(q) ||
      item.answer.toLowerCase().includes(q)
  );
});

const toggleFaq = (id: number) => {
  openFaqId.value = openFaqId.value === id ? null : id;
};

const handleSubmitTicket = () => {
  if (!ticketForm.value.subject.trim() || !ticketForm.value.message.trim()) {
    errorToast(
      "Form Belum Lengkap",
      "Isi subjek dan pesan kendala sebelum mengirim tiket."
    );
    return;
  }

  isSubmitting.value = true;
  setTimeout(() => {
    isSubmitting.value = false;
    successToast(
      "Tiket Terkirim",
      "Tim dukungan teknis akan segera menindaklanjuti kendala Anda."
    );
    ticketForm.value.subject = "";
    ticketForm.value.message = "";
  }, 700);
};
</script>

<template>
  <div class="space-y-8">
    <!-- Hero Banner -->
    <div
      class="relative bg-gradient-to-r from-indigo-900 via-indigo-800 to-slate-900 rounded-3xl p-8 text-white shadow-xl overflow-hidden"
    >
      <div
        class="absolute -right-10 -bottom-10 w-72 h-72 bg-teal-400/10 rounded-full blur-3xl"
      ></div>

      <div class="relative z-10 max-w-2xl space-y-4">
        <div class="inline-flex items-center gap-2 px-3 py-1 bg-white/10 rounded-full text-xs font-semibold backdrop-blur-md">
          <LifeBuoy class="w-3.5 h-3.5 text-teal-300" />
          Pusat Bantuan & Dukungan Admin
        </div>

        <h1 class="text-3xl font-extrabold tracking-tight sm:text-4xl">
          Ada Yang Bisa Kami Bantu?
        </h1>
        <p class="text-indigo-200 text-sm sm:text-base leading-relaxed">
          Temukan jawaban atas pertanyaan umum atau hubungi tim bantuan teknis kami kapan saja.
        </p>

        <!-- Search Bar -->
        <div class="relative pt-2">
          <Search
            class="absolute left-4 top-1/2 -translate-y-1/2 w-5 h-5 text-gray-400"
          />
          <Input
            v-model="searchQuery"
            placeholder="Cari pertanyaan atau kata kunci bantuan..."
            class="pl-12 bg-white text-gray-900 border-none h-12 rounded-xl shadow-lg focus-visible:ring-2 focus-visible:ring-teal-400"
          />
        </div>
      </div>
    </div>

    <!-- Quick Contact Cards -->
    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
      <Card class="shadow-sm hover:shadow-md transition">
        <CardContent class="p-6 flex items-start gap-4">
          <div class="p-3 bg-emerald-100 text-emerald-600 rounded-2xl shrink-0">
            <MessageCircle class="w-6 h-6" />
          </div>
          <div class="space-y-1">
            <h3 class="font-bold text-gray-900">WhatsApp Support</h3>
            <p class="text-xs text-gray-500">Respon cepat 24/7 via WhatsApp</p>
            <p class="text-sm font-semibold text-emerald-600 pt-1">+62 812-9988-7766</p>
          </div>
        </CardContent>
      </Card>

      <Card class="shadow-sm hover:shadow-md transition">
        <CardContent class="p-6 flex items-start gap-4">
          <div class="p-3 bg-indigo-100 text-indigo-600 rounded-2xl shrink-0">
            <Mail class="w-6 h-6" />
          </div>
          <div class="space-y-1">
            <h3 class="font-bold text-gray-900">Email Support</h3>
            <p class="text-xs text-gray-500">Bantuan teknis & pertanyaan umum</p>
            <p class="text-sm font-semibold text-indigo-600 pt-1">help@karimunjawatravel.com</p>
          </div>
        </CardContent>
      </Card>

      <Card class="shadow-sm hover:shadow-md transition">
        <CardContent class="p-6 flex items-start gap-4">
          <div class="p-3 bg-purple-100 text-purple-600 rounded-2xl shrink-0">
            <PhoneCall class="w-6 h-6" />
          </div>
          <div class="space-y-1">
            <h3 class="font-bold text-gray-900">Call Center</h3>
            <p class="text-xs text-gray-500">Jam Operasional (08:00 - 17:00 WIB)</p>
            <p class="text-sm font-semibold text-purple-600 pt-1">(024) 876-5432</p>
          </div>
        </CardContent>
      </Card>
    </div>

    <!-- FAQ & Ticket Section -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
      <!-- FAQ Section -->
      <div class="lg:col-span-2 space-y-4">
        <div class="flex items-center justify-between">
          <h2 class="text-xl font-bold text-gray-900 flex items-center gap-2">
            <HelpCircle class="w-5 h-5 text-indigo-600" />
            Pertanyaan Sering Diajukan (FAQ)
          </h2>
          <Badge variant="outline" class="text-gray-500">
            {{ filteredFaqs.length }} topik ditemukan
          </Badge>
        </div>

        <div class="space-y-3">
          <div
            v-for="item in filteredFaqs"
            :key="item.id"
            class="border border-gray-200 rounded-2xl bg-white overflow-hidden transition shadow-sm"
          >
            <button
              @click="toggleFaq(item.id)"
              class="w-full px-6 py-4 flex items-center justify-between text-left font-semibold text-gray-900 hover:bg-gray-50 transition"
            >
              <span>{{ item.question }}</span>
              <ChevronDown
                :class="[
                  'w-5 h-5 text-gray-400 transition-transform duration-200',
                  openFaqId === item.id ? 'rotate-180 text-indigo-600' : '',
                ]"
              />
            </button>

            <div
              v-if="openFaqId === item.id"
              class="px-6 pb-5 pt-1 text-sm text-gray-600 leading-relaxed border-t border-gray-100 bg-slate-50/50"
            >
              {{ item.answer }}
            </div>
          </div>

          <div
            v-if="filteredFaqs.length === 0"
            class="p-8 text-center bg-gray-50 rounded-2xl border border-dashed border-gray-200 text-gray-500"
          >
            Tidak ada FAQ yang sesuai dengan kata kunci "{{ searchQuery }}".
          </div>
        </div>
      </div>

      <!-- Ticket Form Card -->
      <div>
        <Card class="shadow-md border-indigo-100">
          <CardHeader>
            <CardTitle class="text-lg font-bold flex items-center gap-2">
              <Send class="w-4 h-4 text-indigo-600" />
              Kirim Tiket Kendala
            </CardTitle>
            <CardDescription>
              Isi form jika Anda membutuhkan bantuan teknis khusus.
            </CardDescription>
          </CardHeader>
          <CardContent class="space-y-4">
            <div class="space-y-1.5">
              <label class="text-xs font-semibold text-gray-700">Kategori Kendala</label>
              <select
                v-model="ticketForm.category"
                class="w-full h-10 px-3 rounded-lg border border-gray-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 bg-white"
              >
                <option value="booking">Sistem Pemesanan / Booking</option>
                <option value="payment">Transaksi & Pembayaran</option>
                <option value="account">Akses Akun & Keamanan</option>
                <option value="other">Lainnya</option>
              </select>
            </div>

            <div class="space-y-1.5">
              <label class="text-xs font-semibold text-gray-700">Subjek</label>
              <Input
                v-model="ticketForm.subject"
                placeholder="Contoh: Kendala cetak invoice"
              />
            </div>

            <div class="space-y-1.5">
              <label class="text-xs font-semibold text-gray-700">Detail Pesan Kendala</label>
              <Textarea
                v-model="ticketForm.message"
                placeholder="Jelaskan masalah yang Anda hadapi secara rinci..."
                rows="4"
              />
            </div>

            <Button
              @click="handleSubmitTicket"
              :disabled="isSubmitting"
              class="w-full bg-indigo-600 hover:bg-indigo-500 text-white font-semibold gap-2 shadow-md"
            >
              <Send class="w-4 h-4" />
              {{ isSubmitting ? "Mengirim Tiket..." : "Kirim Tiket Bantuan" }}
            </Button>
          </CardContent>
        </Card>
      </div>
    </div>
  </div>
</template>
