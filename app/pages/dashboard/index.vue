<template>
  <div class="min-h-screen bg-white font-sans text-slate-900">
    <!-- Navbar -->
    <nav class="fixed top-0 w-full bg-blue-600 text-white z-50 shadow-md">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-16 items-center">
          <div class="flex items-center gap-2">
            <div class="bg-white text-blue-600 px-2 py-1 rounded font-black text-xl">BK</div>
            <span class="text-xl font-bold tracking-tight">Bursa Kerja</span>
          </div>
          <div class="hidden md:flex items-center gap-6 text-sm font-medium">
            <a href="#" class="hover:text-blue-200 transition-colors">Beranda</a>
            <a href="#" class="hover:text-blue-200 transition-colors">Lowongan</a>
            <a href="#" class="hover:text-blue-200 transition-colors">Acara</a>
            <a href="#" class="hover:text-blue-200 transition-colors">Berita</a>
          </div>
          <div class="flex items-center gap-3">
            <button class="text-sm font-bold border border-white px-4 py-1.5 rounded-full hover:bg-white hover:text-blue-600 transition-all">Masuk</button>
            <button class="text-sm font-bold bg-white text-blue-600 px-4 py-1.5 rounded-full hover:bg-blue-50 transition-all">Daftar</button>
          </div>
        </div>
      </div>
    </nav>

    <!-- Hero Section -->
    <section class="pt-40 pb-20 px-4">
      <div class="max-w-4xl mx-auto text-center">
        <h1 class="text-4xl md:text-5xl font-black text-slate-800 mb-6">
          Temukan Karir Impianmu
        </h1>
        <p class="text-lg text-slate-600 mb-10 leading-relaxed">
          Platform penghubung antara siswa SMK dengan dunia industri. Ribuan lowongan kerja menunggumu!
        </p>
        
        <!-- Search Bar -->
        <div class="max-w-2xl mx-auto bg-white p-2 rounded-2xl shadow-xl border border-slate-100 flex flex-col md:flex-row gap-2">
          <div class="flex-1 flex items-center px-4 gap-3 border-b md:border-b-0 md:border-r border-slate-100">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-slate-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
            <input type="text" placeholder="Cari posisi atau perusahaan..." class="w-full py-3 outline-none text-sm" />
          </div>
          <button class="bg-blue-600 text-white px-8 py-3 rounded-xl font-bold hover:bg-blue-700 transition-all active:scale-95">
            Cari Lowongan
          </button>
        </div>
      </div>
    </section>

    <!-- Stats Section -->
    <section class="py-10 bg-slate-50 border-y border-slate-100">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div v-for="stat in stats" :key="stat.label" class="text-center">
            <div class="text-4xl font-black text-slate-800 mb-1">{{ stat.value }}</div>
            <div class="text-sm font-medium text-slate-500">{{ stat.label }}</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Lowongan Terbaru Section -->
    <section class="py-20 max-w-7xl mx-auto px-4">
      <div class="flex justify-between items-center mb-10">
        <div>
          <h2 class="text-3xl font-bold text-slate-800">Lowongan Terbaru</h2>
          <p class="text-slate-500 mt-1">Peluang kerja terbaru untuk kamu</p>
        </div>
        <a href="#" class="text-blue-600 font-bold hover:underline flex items-center gap-1">
          Lihat Semua
          <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3" />
          </svg>
        </a>
      </div>

      <!-- Job List -->
      <div class="space-y-6">
        <div v-for="job in jobs" :key="job.title" class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm hover:shadow-md transition-all">
          <div class="flex flex-col md:flex-row gap-6 items-start md:items-center">
            <!-- Logo Placeholder -->
            <div class="w-20 h-20 bg-blue-600 rounded-2xl flex items-center justify-center text-white font-black text-2xl shrink-0">
              {{ job.company.substring(0, 2) }}
            </div>
            
            <div class="flex-1">
              <div class="flex flex-wrap items-center gap-3 mb-2">
                <h3 class="text-xl font-bold text-slate-800">{{ job.title }}</h3>
                <span class="px-3 py-1 bg-slate-100 text-slate-600 text-xs font-bold rounded-full uppercase">{{ job.type }}</span>
              </div>
              <p class="text-slate-600 font-medium mb-6">{{ job.company }}</p>
              
              <div class="flex flex-wrap gap-6 text-sm text-slate-500">
                <div class="flex items-center gap-2">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-blue-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                  </svg>
                  {{ job.location }}
                </div>
                <div class="flex items-center gap-2">
                  <div class="w-8 h-8 bg-slate-800 text-white rounded-full flex items-center justify-center font-bold text-xs">$</div>
                  <span class="font-bold text-slate-700">{{ job.salary }}</span>
                </div>
              </div>
            </div>
            
            <div class="w-full md:w-auto">
              <button class="w-full md:w-auto px-8 py-3 bg-blue-600 text-white rounded-xl font-bold hover:bg-blue-700 transition-all active:scale-95 shadow-lg shadow-blue-100">
                Lamar Sekarang
              </button>
            </div>
          </div>
          <p class="mt-6 text-sm text-slate-500 leading-relaxed border-t pt-6">
            Membangun dan mengembangkan user interface untuk aplikasi web perusahaan menggunakan Vue.js dan React.
          </p>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-12">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="text-sm text-slate-400">© 2026 BKK SMKN 1 Garut. Dibuat dengan dedikasi untuk Alumni.</p>
      </div>
    </footer>
  </div>
</template>

<script setup>
const stats = [
  { label: 'Lowongan Aktif', value: '500+' },
  { label: 'Perusahaan', value: '200+' },
  { label: 'Alumni Bekerja', value: '1000+' }
];

const jobs = [
  {
    title: 'Frontend Developer',
    company: 'PT Teknologi Indonesia',
    type: 'Full-time',
    location: 'Jakarta Selatan',
    salary: 'Rp 5.000.000 - Rp 8.000.000'
  }
];
</script>

<style>
/* Memastikan Tailwind ter-render meskipun ada masalah loading di lokal */
@import url('https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css');

body {
  margin: 0;
  padding: 0;
}
</style>