<template>
  <section id="about" class="py-28 px-6 bg-[#efe3d1]">
    <div
      class="max-w-7xl mx-auto grid lg:grid-cols-2 gap-20 items-center"
    >

      <!-- Image -->
      <div class="relative">

        <img
          src="https://images.unsplash.com/photo-1514933651103-005eec06c04b?q=80&w=1200&auto=format&fit=crop"
          alt="Coffee Shop"
          class="rounded-[40px] h-[600px] w-full object-cover shadow-2xl"
        />

        <!-- Floating Card -->
        <div
          class="absolute -bottom-8 -right-8 bg-[#4b2e1f] text-white p-8 rounded-3xl shadow-2xl w-60"
        >
          <h3 class="text-4xl font-black mb-2">
            5+
          </h3>

          <p class="text-gray-300 leading-relaxed">
            Tahun menghadirkan pengalaman kopi modern.
          </p>
        </div>

      </div>

      <!-- Content -->
      <div>

        <p
          class="uppercase tracking-[5px] text-[#8b5e3c] font-bold text-sm mb-5"
        >
          Tentang Elpida
        </p>

        <h2
          class="text-5xl font-black leading-tight text-[#4b2e1f] mb-8"
        >
          Rumah Kopi
          <span class="block">
            Bernuansa Joglo Tradisional
          </span>
        </h2>

        <p class="text-lg text-gray-600 leading-relaxed mb-8">
          Elpida Coffee menghadirkan suasana rumah Jawa klasik 
          dengan interior kayu jati, 
          area pendopo hangat, 
          dan aroma kopi nusantara yang menenangkan untuk setiap pertemuan dan cerita.
        </p>

        <!-- Features -->
        <div class="grid grid-cols-2 gap-5 mb-10">

          <div class="bg-[#f5e6d3] p-6 rounded-3xl">
            <h4 class="text-3xl font-black text-[#4b2e1f] mb-2">
              More
            </h4>

            <p class="text-gray-600">
              Signature Menu
            </p>
          </div>

          <div class="bg-[#f5e6d3] p-6 rounded-3xl">
            <h4 class="text-3xl font-black text-[#4b2e1f] mb-2">
              1000+
            </h4>

            <p class="text-gray-600">
              Happy Customer
            </p>
          </div>

        </div>

        <!-- Button -->
        <button
          class="bg-[#4b2e1f] hover:bg-[#6b442c] transition text-white px-8 py-4 rounded-full font-semibold shadow-xl"
        >
          Learn More
        </button>

      </div>

    </div>
  </section>
</template>