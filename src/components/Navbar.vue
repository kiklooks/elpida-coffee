<template>
  <header class="fixed top-0 left-0 w-full z-50 bg-white/80 backdrop-blur-md shadow-sm">
    <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">

      <div class="flex items-center gap-3">

  <img
    src="@/assets/images/elpida_logo.png"
    alt="Elpida Coffee"
    class="w-15 h-15 object-contain"
  />

  <div>
    <h1 class="text-2xl font-black text-[#4b2e1f] leading-tight">
      Elpida Coffee
    </h1>

    <p class="text-sm text-[#8b5e3c]">
      Joglo & Traditional Coffee
    </p>
  </div>

</div>

      <nav class="hidden md:flex gap-8 font-medium">
        <a href="#home" class="hover:text-[#8b5e3c] transition">
          Home
        </a>

        <a href="#menu" class="hover:text-[#8b5e3c] transition">
          Menu
        </a>

        <a href="#about" class="hover:text-[#8b5e3c] transition">
          About
        </a>

        <a href="#contact" class="hover:text-[#8b5e3c] transition">
          Contact
        </a>
      </nav>

      <button class="bg-[#4b2e1f] text-white px-6 py-3 rounded-full font-semibold hover:bg-[#6b442c] transition">
        Order Now
      </button>

    </div>
  </header>
</template>