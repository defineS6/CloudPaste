<template>
  <div class="relative" ref="buttonRef">
    <button
      type="button"
      @click="toggleLanguageMenu"
      :class="[
        'inline-flex items-center gap-1 px-2 py-1.5 rounded-md text-xs font-medium focus:outline-none focus-visible:ring-2 focus-visible:ring-primary-500 transition-colors',
        darkMode ? 'text-gray-300 hover:text-white hover:bg-gray-700' : 'text-gray-500 hover:text-gray-800 hover:bg-gray-100',
      ]"
      :aria-label="$t('language.toggle')"
    >
      <span class="sr-only">{{ $t("language.toggle") }}</span>
      <IconTranslate size="sm" class="w-4 h-4" aria-hidden="true" />
      <span class="uppercase tracking-wider">{{ currentLanguage === "zh-CN" ? "ZH" : "EN" }}</span>
    </button>

    <!-- 语言选择下拉菜单 -->
    <div
      v-show="showLanguageMenu"
      class="absolute right-0 mt-1.5 py-1 w-32 rounded-md shadow-lg z-50"
      :class="darkMode ? 'bg-gray-800 border border-gray-700' : 'bg-white border border-gray-200'"
    >
      <a
        href="#"
        @click.prevent="changeLanguage('zh-CN')"
        class="block px-3 py-1.5 text-sm"
        :class="[
          currentLanguage === 'zh-CN' ? (darkMode ? 'bg-gray-700 text-white font-medium' : 'bg-gray-100 text-gray-900 font-medium') : '',
          darkMode ? 'text-gray-300 hover:bg-gray-700 hover:text-white' : 'text-gray-700 hover:bg-gray-100 hover:text-gray-900',
        ]"
      >
        {{ $t("language.zh") }}
      </a>
      <a
        href="#"
        @click.prevent="changeLanguage('en-US')"
        class="block px-3 py-1.5 text-sm"
        :class="[
          currentLanguage === 'en-US' ? (darkMode ? 'bg-gray-700 text-white font-medium' : 'bg-gray-100 text-gray-900 font-medium') : '',
          darkMode ? 'text-gray-300 hover:bg-gray-700 hover:text-white' : 'text-gray-700 hover:bg-gray-100 hover:text-gray-900',
        ]"
      >
        {{ $t("language.en") }}
      </a>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";
import { useLocalStorage, onClickOutside } from "@vueuse/core";
import { useI18n } from "vue-i18n";
import { saveLanguagePreference } from "../i18n";
import { IconTranslate } from "@/components/icons";

const props = defineProps({
  darkMode: {
    type: Boolean,
    default: false,
  },
});

const { locale } = useI18n();
const buttonRef = ref(null);
const showLanguageMenu = ref(false);
const currentLanguage = computed(() => locale.value);
const storedLanguage = useLocalStorage("language", locale.value);

// 初始化时检查当前语言
onMounted(() => {
  // 确保语言与本地存储一致
  if (storedLanguage.value && storedLanguage.value !== locale.value) {
    locale.value = storedLanguage.value;
  }
});

// 切换语言菜单显示状态
const toggleLanguageMenu = () => {
  showLanguageMenu.value = !showLanguageMenu.value;
};

// 切换语言
const changeLanguage = (lang) => {
  locale.value = lang;
  saveLanguagePreference(lang);
  showLanguageMenu.value = false;

  // 触发全局事件，用于通知其他组件语言已更改
  window.dispatchEvent(new CustomEvent("languageChanged", { detail: { locale: lang } }));
};

// 点击外部关闭菜单（VueUse 自动管理监听器与清理）
onClickOutside(buttonRef, () => {
  if (!showLanguageMenu.value) return;
  showLanguageMenu.value = false;
});
</script>
