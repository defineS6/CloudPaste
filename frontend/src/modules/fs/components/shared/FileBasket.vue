<template>
  <div>
    <!-- 文件篮按钮 -->
    <button
      type="button"
      @click="toggleBasket"
      class="relative inline-flex items-center justify-center p-2 sm:px-3 sm:py-1.5 rounded-md border transition-colors duration-150 text-xs sm:text-sm font-medium focus:outline-none focus-visible:ring-2 focus-visible:ring-primary-500"
      :class="
        hasCollection
          ? darkMode
            ? 'bg-primary-900/30 border-primary-700 text-primary-300 hover:bg-primary-900/50'
            : 'bg-primary-50 border-primary-200 text-primary-700 hover:bg-primary-100/70'
          : darkMode
          ? 'bg-gray-800 border-gray-700 hover:bg-gray-700 text-gray-200'
          : 'bg-white border-gray-200 hover:bg-gray-50 text-gray-700'
      "
      :title="basketTitle"
    >
      <!-- 文件篮图标 -->
      <IconShoppingCart size="sm" class="w-4 h-4 sm:mr-1.5" aria-hidden="true" />

      <!-- 按钮文本 -->
      <span class="whitespace-nowrap hidden sm:inline">{{ basketButtonText }}</span>

      <!-- 文件数量徽章 -->
    </button>

    <!-- 文件篮面板 (Popover) -->
    <FileBasketPanel
      v-if="isBasketOpen"
      :is-open="isBasketOpen"
      :dark-mode="darkMode"
      @close="closeBasket"
      @task-created="$emit('task-created', $event)"
      @show-message="$emit('show-message', $event)"
    />
  </div>
</template>

<script setup>
import { computed } from "vue";
import { useI18n } from "vue-i18n";
import { useFileBasket } from "@/composables/file-system/useFileBasket.js";
import { IconShoppingCart } from "@/components/icons";
import FileBasketPanel from "./FileBasketPanel.vue";

const { t } = useI18n();

const props = defineProps({
  darkMode: {
    type: Boolean,
    default: false,
  },
});

const emit = defineEmits(["task-created", "show-message"]);

// 使用文件篮composable
const { collectionCount, hasCollection, directoryCount, basketButtonText, toggleBasket, isBasketOpen, closeBasket } = useFileBasket();

// 文件篮按钮 title 信息
const basketTitle = computed(() => {
  if (!hasCollection.value) {
    return t("fileBasket.panel.empty");
  }
  return t("fileBasket.panel.summary", {
    fileCount: collectionCount.value,
    directoryCount: directoryCount.value,
  });
});
</script>
