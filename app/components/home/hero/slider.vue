<template>
  <div
    class="w-full overflow-hidden rounded-3xl  border border-[#e8f3ec] bg-white"
  >
    <Swiper
      :key="swiperKey"
      :modules="[Autoplay, Pagination, Navigation]"
      :slides-per-view="1"
      :space-between="0"
      :loop="visibleSlides.length > 1"
      :breakpoints="{
        0: { slidesPerView: 1.12, spaceBetween: 12 },
        581: { slidesPerView: 1, spaceBetween: 0 },
      }"
      :autoplay="
        visibleSlides.length > 1
          ? { delay: 4000, disableOnInteraction: false, pauseOnMouseEnter: true }
          : false
      "
      :pagination="visibleSlides.length > 1 ? { clickable: true } : false"
      :navigation="{
        nextEl: '.hero-next',
        prevEl: '.hero-prev',
      }"
      class="hero-swiper"
      dir="rtl"
    >
      <SwiperSlide
        v-for="slide in visibleSlides"
        :key="slide.id"
        class="w-full"
      >
        <nuxt-link
          :to="slide.link || '#'"
          class="relative block w-full h-full overflow-hidden group rounded-2xl"
        >
          <img
            :src="$getImageUrl(slide.image)"
            :alt="slide.title || 'اسلاید'"
            class="w-full h-full object-cover object-center transition-transform duration-700 group-hover:scale-[1.03] max-[580px]:h-auto max-[580px]:object-contain"
            loading="lazy"
          />
          <div
            class="absolute inset-0 bg-gradient-to-l from-black/25 via-transparent to-transparent pointer-events-none"
          ></div>
        </nuxt-link>
      </SwiperSlide>

      <!-- دکمه بعدی (چپ) -->
      <div v-if="visibleSlides.length > 1" class="hero-next custom-nav-btn">
        <img src="/icons/arrow.svg" class="rotate-180" alt="بعدی" />
      </div>

      <!-- دکمه قبلی (راست) -->
      <div v-if="visibleSlides.length > 1" class="hero-prev custom-nav-btn">
        <img src="/icons/arrow.svg" alt="قبلی" />
      </div>
    </Swiper>
  </div>
</template>

<script setup lang="ts">
import "swiper/css";
import "swiper/css/navigation";
import "swiper/css/pagination";

import { Swiper, SwiperSlide } from "swiper/vue";
import { Autoplay, Navigation, Pagination } from "swiper/modules";
import { computed, onMounted, onUnmounted, ref } from "vue";

const { $getImageUrl } = useNuxtApp();

const props = defineProps<{ slides: any[] }>();

/* ===== تشخیص موبایل ===== */
const isMobile = ref(false);
const MOBILE_BREAKPOINT = 580;

function updateIsMobile() {
  isMobile.value = window.innerWidth <= MOBILE_BREAKPOINT;
}

onMounted(() => {
  updateIsMobile();
  window.addEventListener("resize", updateIsMobile);
});

onUnmounted(() => {
  window.removeEventListener("resize", updateIsMobile);
});

/* ===== فیلتر اسلایدها بر اساس نوع ===== */
const visibleSlides = computed(() => {
  const hasTypes = props.slides.some(
    (s) => s.type === "mobile" || s.type === "desktop"
  );

  if (hasTypes) {
    return props.slides.filter((s) =>
      isMobile.value ? s.type === "mobile" : s.type === "desktop"
    );
  }

  const hasMobileImage = props.slides.some((s) => s.mobileImage);
  if (hasMobileImage) {
    return props.slides.map((s) => ({
      ...s,
      image: isMobile.value ? s.mobileImage || s.image : s.image,
    }));
  }

  return props.slides;
});

/* ===== کلید برای بازسازی Swiper هنگام تغییر breakpoint ===== */
const swiperKey = computed(() => (isMobile.value ? "mobile" : "desktop"));
</script>

<style scoped>
/* ===== Swiper ===== */
:deep(.hero-swiper) {
  width: 100%;
  aspect-ratio: 2118 / 480; /* دسکتاپ */
  border-radius: 24px;
  overflow: hidden;
}

/* ===== موبایل: نمایش جزئی اسلاید بعدی/قبلی ===== */
@media (max-width: 580px) {
  :deep(.hero-swiper) {
    aspect-ratio: auto;
    height: auto;
    border-radius: 20px;
    padding: 0 12px; /* فاصله از لبه‌ها تا جزئی از اسلاید کناری دیده شود */
    overflow: visible; /* اجازه دیده‌شدن اسلایدهای کناری */
  }

  :deep(.swiper-slide) {
    height: auto;
  }

  :deep(.swiper-slide a) {
    height: auto;
  }

  :deep(.swiper-wrapper) {
    overflow: visible;
  }
}

/* ===== Pagination ===== */
:deep(.swiper-pagination) {
  bottom: 12px !important;
}

:deep(.swiper-pagination-bullet) {
  width: 8px;
  height: 8px;
  background: #ffffff;
  opacity: 0.85;
  border-radius: 50%;
  transition: all 0.3s ease;
  box-shadow: 0 2px 6px rgba(14, 90, 58, 0.35);
}

:deep(.swiper-pagination-bullet-active) {
  width: 24px;
  height: 8px;
  background: linear-gradient(135deg, #0e5a3a, #8cc63f);
  border-radius: 999px;
  opacity: 1;
  box-shadow: 0 4px 12px rgba(14, 90, 58, 0.55);
}

/* ===== دکمه‌های ناوبری ===== */
:deep(.custom-nav-btn) {
  width: 42px;
  height: 42px;
  background: linear-gradient(135deg, #0e5a3a, #1a7a50);
  border-radius: 14px;
  box-shadow: 0 6px 18px rgba(14, 90, 58, 0.45);
  display: flex;
  align-items: center;
  justify-content: center;
  top: 50%;
  transform: translateY(-50%);
  cursor: pointer;
  z-index: 20;
  position: absolute;
  transition: all 0.25s ease;
  border: 2px solid rgba(255, 255, 255, 0.6);
}

:deep(.custom-nav-btn:hover) {
  background: linear-gradient(135deg, #0b472e, #0e5a3a);
  transform: translateY(-50%) scale(1.08);
  box-shadow: 0 10px 25px rgba(14, 90, 58, 0.6);
}

:deep(.custom-nav-btn img) {
  width: 18px;
  height: 18px;
  filter: brightness(0) invert(1);
}

:deep(.hero-prev) {
  right: 14px !important;
}

:deep(.hero-next) {
  left: 14px !important;
}

:deep(.custom-nav-btn.swiper-button-disabled) {
  background: rgba(255, 255, 255, 0.9) !important;
  border: 2px solid #8cc63f !important;
  opacity: 0.75;
  cursor: not-allowed;
  box-shadow: 0 4px 12px rgba(14, 90, 58, 0.15);
  transform: translateY(-50%) scale(1);
}

:deep(.custom-nav-btn.swiper-button-disabled img) {
  filter: none;
  opacity: 0.7;
}

@media (max-width: 640px) {
  :deep(.custom-nav-btn) {
    width: 36px;
    height: 36px;
    border-radius: 12px;
  }
  :deep(.custom-nav-btn img) {
    width: 15px;
    height: 15px;
  }
}
</style>