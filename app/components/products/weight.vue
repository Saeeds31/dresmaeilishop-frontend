<template>
  <div v-if="filterAttributes.length" class="jb-attr-box flex flex-col gap-2">
    <div
      v-for="attr in filterAttributes"
      :key="attr.id"
      class="jb-attr-group mt-2"
    >
      <!-- هدر گروه -->
      <div
        class="jb-attr-header cursor-pointer select-none"
        @click="toggleCollapse(attr.id)"
      >
        <h2 class="jb-attr-title">{{ attr.name }}</h2>
        <button type="button" class="jb-attr-toggle" @click.stop="toggleCollapse(attr.id)">
          <IconArrowTop v-if="isOpen(attr.id)" />
          <IconArrowBottom v-else />
        </button>
      </div>

      <!-- مقادیر -->
      <transition name="jb-collapse">
        <div v-show="isOpen(attr.id)" class="jb-values-grid">
          <div
            v-for="item in attr.values"
            :key="item.id"
            @click="toggleValue(item.id)"
            class="jb-value-item"
            :class="{ 'is-selected': selectedWeight.includes(item.id) }"
          >
            <span
              v-if="attr.value_type === 'code' && item.extra_value"
              class="jb-color-dot"
              :style="{ backgroundColor: item.extra_value }"
            ></span>
            <span>{{ item.value }}</span>
          </div>
        </div>
      </transition>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from "vue";
import { useCategoryStore } from "~/store/menu.js";

const props = defineProps({
  selectedWeight: { type: Array, default: () => [] },
});

const emit = defineEmits(["update:selectedWeight"]);

const categoryStore = useCategoryStore();

const filterAttributes = computed(() => {
  return (
    categoryStore.filters?.data?.attributes ||
    categoryStore.filters?.attributes ||
    []
  );
});

const collapsedMap = ref(
  Object.fromEntries(
    filterAttributes.value.map((attr) => {
      const hasSelected = attr.values?.some((v) =>
        props.selectedWeight.includes(v.id)
      );
      return [attr.id, !hasSelected];
    })
  )
);

function ensureDefaults() {
  for (const attr of filterAttributes.value) {
    if (collapsedMap.value[attr.id] === undefined) {
      const hasSelected = attr.values?.some((v) =>
        props.selectedWeight.includes(v.id)
      );
      collapsedMap.value[attr.id] = !hasSelected;
    }
  }
}

function isOpen(attrId) {
  return collapsedMap.value[attrId] === false;
}

function toggleCollapse(attrId) {
  collapsedMap.value[attrId] = !collapsedMap.value[attrId];
}

function toggleValue(valueId) {
  const current = props.selectedWeight;
  const next = current.includes(valueId)
    ? current.filter((id) => id !== valueId)
    : [...current, valueId];
  emit("update:selectedWeight", next);
}

watch(
  () => props.selectedWeight,
  () => {
    for (const attr of filterAttributes.value) {
      const hasSelected = attr.values?.some((v) =>
        props.selectedWeight.includes(v.id)
      );
      if (hasSelected) {
        collapsedMap.value[attr.id] = false;
      }
    }
  },
  { deep: true }
);

watch(filterAttributes, ensureDefaults, { immediate: true });
</script>

<style scoped>
.jb-attr-box {
  background: transparent;
}

.jb-attr-group {
  background: #fff;
  border: 1.5px solid rgba(14, 90, 58, 0.1);
  border-radius: 14px;
  padding: 14px 16px;
  transition: all 0.25s ease;
}

.jb-attr-group:hover {
  border-color: rgba(14, 90, 58, 0.2);
  box-shadow: 0 4px 14px rgba(14, 90, 58, 0.08);
}

.jb-attr-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
}

.jb-attr-title {
  font-size: 0.88rem;
  font-weight: 800;
  color: #1a202c;
}

.jb-attr-toggle {
  width: 26px;
  height: 26px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  background: #f1f7f3;
  color: #0e5a3a;
  border: 1.5px solid rgba(14, 90, 58, 0.1);
  transition: all 0.25s ease;
  cursor: pointer;
  padding: 0;
}

.jb-attr-toggle:hover {
  background: #e8f3ec;
}

.jb-values-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  padding: 10px 0 4px;
}

.jb-value-item {
  cursor: pointer;
  text-align: center;
  border: 1.5px solid rgba(14, 90, 58, 0.1);
  background: #fff;
  color: #4a5568;
  padding: 8px 6px;
  border-radius: 10px;
  transition: all 0.2s ease;
  font-size: 0.72rem;
  font-weight: 600;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
}

.jb-value-item:hover {
  border-color: rgba(14, 90, 58, 0.25);
  background: #f1f7f3;
}

.jb-value-item.is-selected {
  background: linear-gradient(135deg, #0e5a3a, #8cc63f);
  color: #fff;
  border-color: transparent;
  box-shadow: 0 4px 10px rgba(14, 90, 58, 0.3);
}

.jb-color-dot {
  display: inline-block;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  border: 1px solid #d1d5db;
  flex-shrink: 0;
}

.jb-collapse-enter-active,
.jb-collapse-leave-active {
  transition: all 0.3s ease;
  max-height: 1000px;
  overflow: hidden;
}

.jb-collapse-enter-from,
.jb-collapse-leave-to {
  opacity: 0;
  max-height: 0;
  padding-top: 0;
  padding-bottom: 0;
}
</style>