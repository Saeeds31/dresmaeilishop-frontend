<!-- app/components/home/OffersSection.vue -->
<template>
  <section class="relative w-full mt-16 mb-24 overflow-hidden">
    <!-- ===== پس‌زمینه سبز برند ===== -->
    <div
      class="absolute inset-0 -z-10"
      style="
        background:
          radial-gradient(1200px 500px at 85% 20%, rgba(140, 198, 63, 0.18), transparent 60%),
          radial-gradient(900px 400px at 10% 80%, rgba(14, 90, 58, 0.10), transparent 60%),
          linear-gradient(180deg, #f4f9f6 0%, #e8f3ec 50%, #f4f9f6 100%);
      "
    ></div>

    <!-- خط تزئینی بالا و پایین برای جداسازی -->
    <div class="absolute top-0 inset-x-0 h-px bg-gradient-to-l from-transparent via-[#0e5a3a]/20 to-transparent"></div>
    <div class="absolute bottom-0 inset-x-0 h-px bg-gradient-to-l from-transparent via-[#0e5a3a]/20 to-transparent"></div>

    <!-- ===== محتوا ===== -->
    <div class="relative w-full px-4 md:px-8 lg:px-12 xl:px-28 py-12 lg:py-16">
      <div class="flex flex-col lg:flex-row gap-6 lg:gap-8 items-stretch">

        <!-- ===== بنر پوستی (سمت راست - ۱ از ۴) ===== -->
        <NuxtLink
          to="/products/محصولات-پوستی"
          class="relative order-1 lg:order-1 w-full hidden lg:block lg:w-1/4 aspect-[9/16] lg:aspect-auto lg:min-h-full rounded-3xl overflow-hidden group shadow-lg hover:shadow-2xl transition-all duration-500 ring-1 ring-[#0e5a3a]/10"
        >
          <img
            src="/images/new_products.jpg"
            alt="محصولات پوستی"
            class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
          />

          <!-- انیمیشن درخشش لوکس از بالا به پایین -->
          <div class="absolute inset-0 z-20 pointer-events-none overflow-hidden">
            <div class="shine-effect"></div>
          </div>

          <!-- گرادیان ملایم پایین برای عمق -->
          <div class="absolute inset-x-0 bottom-0 h-24 bg-gradient-to-t from-black/20 to-transparent z-10 pointer-events-none"></div>
        </NuxtLink>

        <!-- ===== اسلایدر محصولات (سمت چپ - ۳ از ۴) ===== -->
        <div class="order-2 lg:order-2 w-full lg:w-3/4 flex flex-col">
          <div class="relative z-10 w-full flex-1">
            <ClientOnly>
              <HomeSlidersHomeOfferSlider
                :products="new_products"
                :slides-per-view="3"
              />
            </ClientOnly>
          </div>

          <!-- دکمه مشاهده همه -->
          <div class="relative z-10 flex justify-center mt-8">
            <NuxtLink
              to="/products"
              class="group inline-flex items-center gap-2.5 px-8 py-3 rounded-full font-bold text-sm text-white bg-gradient-to-l from-[#0e5a3a] to-[#1a7a50] shadow-lg shadow-[#0e5a3a]/20 hover:shadow-xl hover:shadow-[#0e5a3a]/30 transition-all duration-300 hover:-translate-y-1 relative overflow-hidden"
            >
              <span class="relative z-10">مشاهده همه محصولات</span>
              <svg
                class="w-5 h-5 relative z-10 transition-transform duration-300 group-hover:-translate-x-1"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2.5"
                  d="M15 19l-7-7 7-7"
                />
              </svg>
              <span
                class="absolute inset-0 bg-gradient-to-r from-transparent via-white/30 to-transparent -translate-x-full group-hover:translate-x-full transition-transform duration-700"
              ></span>
            </NuxtLink>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
defineProps(["new_products"]);
</script>

<style scoped>
/* ===== انیمیشن درخشش لوکس از بالا به پایین ===== */
.shine-effect {
  position: absolute;
  top: -100%;
  left: 0;
  width: 100%;
  height: 50%;
  background: linear-gradient(
    to bottom,
    rgba(255, 255, 255, 0) 0%,
    rgba(255, 255, 255, 0.15) 30%,
    rgba(255, 255, 255, 0.4) 50%,
    rgba(255, 255, 255, 0.15) 70%,
    rgba(255, 255, 255, 0) 100%
  );
  transform: skewY(-15deg) translateX(-20%);
  animation: shineFall 4s infinite ease-in-out;
  opacity: 0;
}

@keyframes shineFall {
  0% {
    top: -100%;
    opacity: 0;
  }
  10% {
    opacity: 1;
  }
  35% {
    top: 100%;
    opacity: 0;
  }
  100% {
    top: 100%;
    opacity: 0;
  }
}
</style>