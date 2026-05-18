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
            Coffee &
            <span class="block">
              Non Coffee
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
          class="bg-[#f5e6d3] rounded-[35px] overflow-hidden shadow-2xl hover:-translate-y-3 transition duration-300 flex flex-col"
        >

          <div class="relative">

            <img
              src="@/assets/images/elpida-signature-coffee.jpeg"
              alt="Elpida-Signature-Coffee"
              class="w-full h-80 object-cover"
            />

            <div
              class="absolute top-5 left-5 bg-[#f5e6d3]/90 backdrop-blur-sm px-4 py-2 rounded-full text-sm font-semibold"
            >
              Best Seller
            </div>

          </div>

          <div class="p-8 flex flex-col flex-grow">

            <div class="flex justify-between items-center mb-4">

              <h3 class="text-2xl font-bold text-[#4b2e1f]">
                Elpida Signature Coffee
              </h3>

              <span class="text-[#8b5e3c] font-black text-lg">
                Rp 23.5K
              </span>

            </div>

            <p class="text-gray-600 leading-relaxed mb-6 flex-grow">
              Elpida Signature Coffee is a special blend of premium espresso, creamy fresh milk, smooth creamer, and our signature secret recipe, creating a rich, smooth, and unforgettable coffee experience.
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
          class="bg-[#f5e6d3] rounded-[35px] overflow-hidden shadow-2xl hover:-translate-y-3 transition duration-300 flex flex-col"
        >

          <div class="relative">

            <img
              src="@/assets/images/americano.png"
              alt="Americano"
              class="w-full h-80 object-cover"
            />

            <div
              class="absolute top-5 left-5 bg-[#f5e6d3]/90 backdrop-blur-sm px-4 py-2 rounded-full text-sm font-semibold"
            >
              Classic Coffee
            </div>

          </div>

          <div class="p-8 flex flex-col flex-grow">

            <div class="flex justify-between items-center mb-4">

              <h3 class="text-2xl font-bold text-[#4b2e1f]">
                Americano
              </h3>

              <span class="text-[#8b5e3c] font-black text-lg">
                Rp 20K
              </span>

            </div>

            <p class="text-gray-600 leading-relaxed mb-6 flex-grow">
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

        <!-- Card 3 -->
        <div
          class="bg-[#f5e6d3] rounded-[35px] overflow-hidden shadow-2xl hover:-translate-y-3 transition duration-300 flex flex-col"
        >

          <div class="relative">

            <img
              src="@/assets/images/kopi-susu-gula-aren.png"
              alt="Kopi-Susu-Gula-Aren"
              class="w-full h-80 object-cover"
            />

            <div
              class="absolute top-5 left-5 bg-[#f5e6d3]/90 backdrop-blur-sm px-4 py-2 rounded-full text-sm font-semibold"
            >
              Coffee
            </div>

          </div>

          <div class="p-8 flex flex-col flex-grow">

            <div class="flex justify-between items-center mb-4">

              <h3 class="text-2xl font-bold text-[#4b2e1f]">
                Kopi Susu Gula Aren
              </h3>

              <span class="text-[#8b5e3c] font-black text-lg">
                Rp 23.5K
              </span>

            </div>

            <p class="text-gray-600 leading-relaxed mb-6 flex-grow">
              Creamy fresh milk blended with smooth creamer, rich espresso, and premium palm sugar, creating a silky, sweet, and perfectly balanced coffee experience.
            </p>

            <button
              class="w-full bg-[#4b2e1f] hover:bg-[#6b442c] transition text-white py-4 rounded-2xl font-semibold"
            >
              Add To Cart
            </button>

          </div>

        </div>

        <!-- Card 4 -->
        <div
          class="bg-[#f5e6d3] rounded-[35px] overflow-hidden shadow-2xl hover:-translate-y-3 transition duration-300 flex flex-col"
        >

          <div class="relative">

            <img
              src="@/assets/images/salted-caramel-latte.png"
              alt="Salted-Caramel-Latte"
              class="w-full h-80 object-cover"
            />

            <div
              class="absolute top-5 left-5 bg-[#f5e6d3]/90 backdrop-blur-sm px-4 py-2 rounded-full text-sm font-semibold"
            >
              Coffee
            </div>

          </div>

          <div class="p-8 flex flex-col flex-grow">

            <div class="flex justify-between items-center mb-4">

              <h3 class="text-2xl font-bold text-[#4b2e1f]">
                Salted Caramel Latte
              </h3>

              <span class="text-[#8b5e3c] font-black text-lg">
                Rp 23.5K
              </span>

            </div>

            <p class="text-gray-600 leading-relaxed mb-6 flex-grow">
              A smooth blend of fresh milk, creamy creamer, rich espresso, and sweet salted caramel sauce, creating a perfect balance of sweetness and a hint of savory flavor.
            </p>

            <button
              class="w-full bg-[#4b2e1f] hover:bg-[#6b442c] transition text-white py-4 rounded-2xl font-semibold"
            >
              Add To Cart
            </button>

          </div>

        </div>

        <!-- Card 5 -->
        <div
          class="bg-[#f5e6d3] rounded-[35px] overflow-hidden shadow-2xl hover:-translate-y-3 transition duration-300 flex flex-col"
        >

          <div class="relative">

            <img
              src="@/assets/images/salted-caramel-milk.png"
              alt="Salted-Caramel-Milk"
              class="w-full h-80 object-cover"
            />

            <div
              class="absolute top-5 left-5 bg-[#f5e6d3]/90 backdrop-blur-sm px-4 py-2 rounded-full text-sm font-semibold"
            >
              Non Coffee
            </div>

          </div>

          <div class="p-8 flex flex-col flex-grow">

            <div class="flex justify-between items-center mb-4">

              <h3 class="text-2xl font-bold text-[#4b2e1f]">
                Salted Caramel Milk
              </h3>

              <span class="text-[#8b5e3c] font-black text-lg">
                Rp 22K
              </span>

            </div>

            <p class="text-gray-600 leading-relaxed mb-6 flex-grow">
              A creamy blend of fresh milk and premium salted caramel with a perfect balance of sweet and salty flavors.
            </p>

            <button
              class="w-full bg-[#4b2e1f] hover:bg-[#6b442c] transition text-white py-4 rounded-2xl font-semibold"
            >
              Add To Cart
            </button>

          </div>

        </div>

        <!-- Card 6 -->
        <div
          class="bg-[#f5e6d3] rounded-[35px] overflow-hidden shadow-2xl hover:-translate-y-3 transition duration-300 flex flex-col"
        >

          <div class="relative">

            <img
              src="@/assets/images/chocolate-milk.png"
              alt="Chocolate-Milk"
              class="w-full h-80 object-cover"
            />

            <div
              class="absolute top-5 left-5 bg-[#f5e6d3]/90 backdrop-blur-sm px-4 py-2 rounded-full text-sm font-semibold"
            >
              Non Coffee
            </div>

          </div>

          <div class="p-8 flex flex-col flex-grow">

            <div class="flex justify-between items-center mb-4">

              <h3 class="text-2xl font-bold text-[#4b2e1f]">
                Chocolate Milk
              </h3>

              <span class="text-[#8b5e3c] font-black text-lg">
                Rp 22K
              </span>

            </div>

            <p class="text-gray-600 leading-relaxed mb-6 flex-grow">
              A rich blend of creamy milk and premium chocolate, served chilled.
            </p>

            <button
              class="w-full bg-[#4b2e1f] hover:bg-[#6b442c] transition text-white py-4 rounded-2xl font-semibold"
            >
              Add To Cart
            </button>

          </div>

        </div>

        <!-- Card 7 -->
        <div
          class="bg-[#f5e6d3] rounded-[35px] overflow-hidden shadow-2xl hover:-translate-y-3 transition duration-300 flex flex-col"
        >

          <div class="relative">

            <img
              src="@/assets/images/red-velvet-latte.png"
              alt="Red-Velvet-Latte"
              class="w-full h-80 object-cover"
            />

            <div
              class="absolute top-5 left-5 bg-[#f5e6d3]/90 backdrop-blur-sm px-4 py-2 rounded-full text-sm font-semibold"
            >
              Coffee
            </div>

          </div>

          <div class="p-8 flex flex-col flex-grow">

            <div class="flex justify-between items-center mb-4">

              <h3 class="text-2xl font-bold text-[#4b2e1f]">
                Red Velvet Coffee Latte
              </h3>

              <span class="text-[#8b5e3c] font-black text-lg">
                Rp 22K
              </span>

            </div>

            <p class="text-gray-600 leading-relaxed mb-6 flex-grow">
              A luxurious blend of creamy fresh milk, smooth creamer, rich espresso, and sweet red velvet flavor, creating a velvety texture with a perfectly balanced taste of coffee and dessert.
            </p>

            <button
              class="w-full bg-[#4b2e1f] hover:bg-[#6b442c] transition text-white py-4 rounded-2xl font-semibold"
            >
              Add To Cart
            </button>

          </div>

        </div>

        <!-- Card 8 -->
        <div
          class="bg-[#f5e6d3] rounded-[35px] overflow-hidden shadow-2xl hover:-translate-y-3 transition duration-300 flex flex-col"
        >

          <div class="relative">

            <img
              src="@/assets/images/red-velvet-milk.png"
              alt="Red-Velvet-Milk"
              class="w-full h-80 object-cover"
            />

            <div
              class="absolute top-5 left-5 bg-[#f5e6d3]/90 backdrop-blur-sm px-4 py-2 rounded-full text-sm font-semibold"
            >
              Non Coffee
            </div>

          </div>

          <div class="p-8 flex flex-col flex-grow">

            <div class="flex justify-between items-center mb-4">

              <h3 class="text-2xl font-bold text-[#4b2e1f]">
                Red Velvet Milk
              </h3>

              <span class="text-[#8b5e3c] font-black text-lg">
                Rp 21K
              </span>

            </div>

            <p class="text-gray-600 leading-relaxed mb-6 flex-grow">
              A creamy blend of fresh milk, premium red velvet sauce and ice.
            </p>

            <button
              class="w-full bg-[#4b2e1f] hover:bg-[#6b442c] transition text-white py-4 rounded-2xl font-semibold"
            >
              Add To Cart
            </button>

          </div>

        </div>

        <!-- Card 9 -->
        <div
          class="bg-[#f5e6d3] rounded-[35px] overflow-hidden shadow-2xl hover:-translate-y-3 transition duration-300 flex flex-col"
        >

          <div class="relative">

            <img
              src="@/assets/images/taro-latte.png"
              alt="Taro-Latte"
              class="w-full h-80 object-cover"
            />

            <div
              class="absolute top-5 left-5 bg-[#f5e6d3]/90 backdrop-blur-sm px-4 py-2 rounded-full text-sm font-semibold"
            >
              Coffee
            </div>

          </div>

          <div class="p-8 flex flex-col flex-grow">

            <div class="flex justify-between items-center mb-4">

              <h3 class="text-2xl font-bold text-[#4b2e1f]">
                Taro Coffee Latte
              </h3>

              <span class="text-[#8b5e3c] font-black text-lg">
                Rp 22K
              </span>

            </div>

            <p class="text-gray-600 leading-relaxed mb-6 flex-grow">
              A unique fusion of creamy fresh milk, smooth creamer, rich espresso, and sweet taro flavor, creating a soft, fragrant, and perfectly balanced coffee experience.
            </p>

            <button
              class="w-full bg-[#4b2e1f] hover:bg-[#6b442c] transition text-white py-4 rounded-2xl font-semibold"
            >
              Add To Cart
            </button>

          </div>

        </div>

        <!-- Card 10 -->
        <div
          class="bg-[#f5e6d3] rounded-[35px] overflow-hidden shadow-2xl hover:-translate-y-3 transition duration-300 flex flex-col"
        >

          <div class="relative">

            <img
              src="@/assets/images/taro-milk.png"
              alt="Taro-Milk"
              class="w-full h-80 object-cover"
            />

            <div
              class="absolute top-5 left-5 bg-[#f5e6d3]/90 backdrop-blur-sm px-4 py-2 rounded-full text-sm font-semibold"
            >
              Non Coffee
            </div>

          </div>

          <div class="p-8 flex flex-col flex-grow">

            <div class="flex justify-between items-center mb-4">

              <h3 class="text-2xl font-bold text-[#4b2e1f]">
                Taro Milk
              </h3>

              <span class="text-[#8b5e3c] font-black text-lg">
                Rp 21K
              </span>

            </div>

            <p class="text-gray-600 leading-relaxed mb-6 flex-grow">
              A smooth blend of creamy milk and premium taro with a fragrant sweet taste and served cold.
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