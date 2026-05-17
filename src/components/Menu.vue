<template>
  <section id="menu" class="py-28 px-6 bg-[#e8d7c0]">

    <div class="max-w-7xl mx-auto">

      <!-- Heading -->
      <div
        class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16"
      >

        <div>
          <p
            class="uppercase tracking-[5px] text-[#8b5e3c] font-bold text-sm mb-5"
          >
            Menu Pilihan
          </p>

          <h2
            class="text-5xl font-black leading-tight text-[#4b2e1f]"
          >
            Kopi Nusantara &
            <span class="block">
              Minuman Tradisional
            </span>
          </h2>
        </div>

        <button
          class="border border-[#4b2e1f] px-8 py-4 rounded-full hover:bg-[#4b2e1f] hover:text-white transition font-semibold"
        >
          View All Menu
        </button>

      </div>

      <!-- Menu Cards -->
      <div class="grid md:grid-cols-3 gap-8">

        <!-- Card 1 -->
        <div
          class="bg-[#f5e6d3] rounded-[35px] overflow-hidden shadow-2xl hover:-translate-y-3 transition duration-300"
        >

          <div class="relative">

            <img
              src="https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?q=80&w=1200&auto=format&fit=crop"
              alt="Coffee"
              class="w-full h-80 object-cover"
            />

            <div
              class="absolute top-5 left-5 bg-[#f5e6d3]/90 backdrop-blur-sm px-4 py-2 rounded-full text-sm font-semibold"
            >
              Best Seller
            </div>

          </div>

          <div class="p-8">

            <div class="flex justify-between items-center mb-4">

              <h3 class="text-2xl font-bold text-[#4b2e1f]">
                Signature Latte
              </h3>

              <span class="text-[#8b5e3c] font-black text-lg">
                Rp 32K
              </span>

            </div>

            <p class="text-gray-600 leading-relaxed mb-6">
              Perpaduan espresso premium dengan creamy milk
              dan aroma kopi yang khas.
            </p>

            <button
              class="w-full bg-[#4b2e1f] hover:bg-[#6b442c] transition text-white py-4 rounded-2xl font-semibold"
            >
              Add To Cart
            </button>

          </div>

        </div>

        <!-- Card 2 -->
        <div
          class="bg-[#f5e6d3] rounded-[35px] overflow-hidden shadow-2xl hover:-translate-y-3 transition duration-300"
        >

          <div class="relative">

            <img
              src="https://images.unsplash.com/photo-1515823064-d6e0c04616a7?q=80&w=1200&auto=format&fit=crop"
              alt="Matcha"
              class="w-full h-80 object-cover"
            />

            <div
              class="absolute top-5 left-5 bg-[#f5e6d3]/90 backdrop-blur-sm px-4 py-2 rounded-full text-sm font-semibold"
            >
              Non Coffee
            </div>

          </div>

          <div class="p-8">

            <div class="flex justify-between items-center mb-4">

              <h3 class="text-2xl font-bold text-[#4b2e1f]">
                Creamy Matcha
              </h3>

              <span class="text-[#8b5e3c] font-black text-lg">
                Rp 35K
              </span>

            </div>

            <p class="text-gray-600 leading-relaxed mb-6">
              Matcha premium dengan tekstur creamy dan rasa
              lembut yang menyegarkan.
            </p>

            <button
              class="w-full bg-[#4b2e1f] hover:bg-[#6b442c] transition text-white py-4 rounded-2xl font-semibold"
            >
              Add To Cart
            </button>

          </div>

        </div>

        <!-- Card 3 -->
        <div
          class="bg-[#f5e6d3] rounded-[35px] overflow-hidden shadow-2xl hover:-translate-y-3 transition duration-300"
        >

          <div class="relative">

            <img
              src="https://images.unsplash.com/photo-1510591509098-f4fdc6d0ff04?q=80&w=1200&auto=format&fit=crop"
              alt="Americano"
              class="w-full h-80 object-cover"
            />

            <div
              class="absolute top-5 left-5 bg-[#f5e6d3]/90 backdrop-blur-sm px-4 py-2 rounded-full text-sm font-semibold"
            >
              Classic Coffee
            </div>

          </div>

          <div class="p-8">

            <div class="flex justify-between items-center mb-4">

              <h3 class="text-2xl font-bold text-[#4b2e1f]">
                Americano
              </h3>

              <span class="text-[#8b5e3c] font-black text-lg">
                Rp 25K
              </span>

            </div>

            <p class="text-gray-600 leading-relaxed mb-6">
              Espresso dengan karakter strong dan aroma kopi
              yang bold serta smooth.
            </p>

            <button
              class="w-full bg-[#4b2e1f] hover:bg-[#6b442c] transition text-white py-4 rounded-2xl font-semibold"
            >
              Add To Cart
            </button>

          </div>

        </div>

      </div>

    </div>

  </section>
</template>