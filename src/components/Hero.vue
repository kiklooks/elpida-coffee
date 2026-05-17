<template>
  <section id="home"
    class="relative min-h-screen flex items-center justify-center overflow-hidden"
  >
    <!-- Background Image -->
    <img
      src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?q=80&w=1600&auto=format&fit=crop"
      alt="Coffee"
      class="absolute inset-0 w-full h-full object-cover"
    />

    <!-- Overlay -->
    <div class="absolute inset-0 bg-[#2b1810]/70"></div>

    <!-- Content -->
    <div class="relative z-10 text-center text-white px-6 max-w-4xl">

      <p class="uppercase tracking-[5px] text-[#d2b48c] font-semibold mb-6">
        Kopi Tradisional Jawa
      </p>

      <h1 class="text-5xl md:text-7xl font-black leading-tight mb-8">
        Hangatnya Suasana,
        <span class="block text-[#8b5e3c]">
          Pendopo & Kopi Nusantara
        </span>
      </h1>

      <p class="text-lg md:text-xl text-gray-200 leading-relaxed mb-10">
        Nikmati kopi nusantara dengan suasana rumah joglo, kayu-kayu tua, dan ambience hangat khas Jawa yang menenangkan.
      </p>

      <div class="flex flex-wrap justify-center gap-4">

        <button
          class="bg-[#8b5e3c] hover:bg-[#6b442c] transition px-8 py-4 rounded-full font-semibold text-lg"
        >
          Explore Menu
        </button>

        <button
          class="border border-white/30 bg-white/10 backdrop-blur-sm hover:bg-white/20 transition px-8 py-4 rounded-full font-semibold text-lg"
        >
          Visit Store
        </button>

      </div>
    </div>
  </section>
</template>