<template>
  <div class="editor-form mt-3 border-t pt-3 w-full" :class="darkMode ? 'border-gray-800' : 'border-gray-200'">
    <!-- 紧凑操作底栏：默认折叠可选参数，突出主操作 -->
    <div class="submit-section flex flex-wrap items-center justify-between gap-3">
      <div class="flex flex-wrap items-center gap-2 min-w-0">
        <button
          type="button"
          @click="showShareOptions = !showShareOptions"
          class="inline-flex items-center gap-1.5 px-3 py-1.5 text-xs sm:text-sm font-medium rounded-md border transition-colors focus:outline-none focus-visible:ring-2 focus-visible:ring-primary-500"
          :class="
            showShareOptions
              ? darkMode
                ? 'bg-gray-800 border-gray-600 text-gray-100'
                : 'bg-gray-100 border-gray-300 text-gray-900'
              : darkMode
              ? 'bg-gray-800/60 border-gray-700 text-gray-300 hover:bg-gray-800'
              : 'bg-white border-gray-200 text-gray-700 hover:bg-gray-50'
          "
        >
          <span>{{ $t("file.shareSettings") }}</span>
          <IconChevronDown
            size="xs"
            class="transition-transform duration-150"
            :class="showShareOptions ? 'rotate-180' : ''"
            aria-hidden="true"
          />
        </button>

        <!-- 当前分享策略摘要标签 -->
        <span
          class="inline-flex items-center px-2 py-0.5 rounded text-xs tabular-nums"
          :class="darkMode ? 'bg-gray-800 text-gray-400 border border-gray-700' : 'bg-gray-100 text-gray-600'"
        >
          {{ formData.is_public ? $t("markdown.form.publicAccess") : $t("markdown.form.privateAccess") }}
          <span class="mx-1 opacity-50">·</span>
          {{ expirySummaryText }}
        </span>
        <span
          v-if="formData.password"
          class="inline-flex items-center px-2 py-0.5 rounded text-xs"
          :class="darkMode ? 'bg-primary-900/30 text-primary-300 border border-primary-800/50' : 'bg-primary-50 text-primary-700 border border-primary-200'"
        >
          {{ $t("markdown.form.password") }}
        </span>
        <span
          v-if="formData.customLink"
          class="inline-flex items-center px-2 py-0.5 rounded text-xs font-mono truncate max-w-[140px]"
          :class="darkMode ? 'bg-gray-800 text-gray-300 border border-gray-700' : 'bg-gray-100 text-gray-700'"
        >
          /{{ formData.customLink }}
        </span>
      </div>

      <div class="flex items-center gap-3 ml-auto">
        <span
          v-if="savingStatus"
          class="text-xs sm:text-sm"
          :class="[isErrorMessage(savingStatus) ? (darkMode ? 'text-red-400' : 'text-red-600') : darkMode ? 'text-gray-300' : 'text-gray-600']"
        >
          {{ savingStatus }}
        </span>
        <button type="button" class="btn-primary disabled:opacity-60 disabled:cursor-not-allowed" @click="handleSubmit" :disabled="isSubmitting || !hasPermission">
          {{ isSubmitting ? $t("markdown.form.creating") : $t("markdown.form.createShare") }}
        </button>
      </div>
    </div>

    <!-- 可折叠的高级分享参数面板 -->
    <div
      v-show="showShareOptions"
      class="mt-3 p-3.5 sm:p-4 rounded-lg border"
      :class="darkMode ? 'bg-gray-900/40 border-gray-800' : 'bg-gray-50/70 border-gray-200'"
    >
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
        <div>
          <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ $t("markdown.form.title") }}</label>
          <input
            type="text"
            class="form-input"
            :class="getInputClasses()"
            :placeholder="$t('markdown.form.titlePlaceholder')"
            v-model="formData.title"
            :disabled="!hasPermission"
          />
        </div>

        <div>
          <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ $t("markdown.form.remark") }}</label>
          <input
            type="text"
            class="form-input"
            :class="getInputClasses()"
            :placeholder="$t('markdown.form.remarkPlaceholder')"
            v-model="formData.remark"
            :disabled="!hasPermission"
          />
        </div>

        <div>
          <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ $t("markdown.form.customLink") }}</label>
          <input
            type="text"
            class="form-input font-mono"
            :class="[getInputClasses(), slugError ? (darkMode ? '!border-red-500' : '!border-red-600') : '']"
            :placeholder="$t('markdown.form.customLinkPlaceholder')"
            v-model="formData.customLink"
            :disabled="!hasPermission"
            @input="validateCustomLink"
          />
          <p v-if="slugError" class="mt-1 text-xs" :class="darkMode ? 'text-red-400' : 'text-red-600'">{{ slugError }}</p>
        </div>

        <div>
          <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ $t("markdown.form.password") }}</label>
          <input
            type="text"
            class="form-input"
            :class="getInputClasses()"
            :placeholder="$t('markdown.form.passwordPlaceholder')"
            v-model="formData.password"
            :disabled="!hasPermission"
          />
        </div>

        <div>
          <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ $t("markdown.form.expiryTime") }}</label>
          <select class="form-input" :class="getInputClasses()" v-model="formData.expiry_time" :disabled="!hasPermission">
            <option value="1">1 {{ $t("markdown.form.expiryHour") }}</option>
            <option value="24">1 {{ $t("markdown.form.expiryDay") }}</option>
            <option value="168">7 {{ $t("markdown.form.expiryDay") }}</option>
            <option value="720">30 {{ $t("markdown.form.expiryDay") }}</option>
            <option value="0">{{ $t("markdown.form.expiryNever") }}</option>
          </select>
        </div>

        <div>
          <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ $t("markdown.form.maxViews") }}</label>
          <input
            type="number"
            min="0"
            step="1"
            pattern="\d*"
            class="form-input tabular-nums"
            :class="getInputClasses()"
            :placeholder="$t('markdown.form.maxViewsPlaceholder')"
            v-model.number="formData.max_views"
            @input="validateMaxViews"
            :disabled="!hasPermission"
          />
        </div>

        <div class="sm:col-span-2 flex flex-col justify-center">
          <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ $t("markdown.form.visibility") }}</label>
          <div class="flex items-center gap-3 mt-1">
            <button
              type="button"
              @click="formData.is_public = !formData.is_public"
              :disabled="!hasPermission"
              class="relative inline-flex h-5 w-9 items-center rounded transition-colors focus:outline-none focus-visible:ring-2 focus-visible:ring-primary-500"
              :class="[
                formData.is_public
                  ? 'bg-primary-600'
                  : darkMode
                  ? 'bg-gray-700'
                  : 'bg-gray-300',
                !hasPermission ? 'opacity-50 cursor-not-allowed' : 'cursor-pointer',
              ]"
            >
              <span
                class="inline-block h-3.5 w-3.5 transform rounded-sm bg-white transition-transform"
                :class="formData.is_public ? 'translate-x-5' : 'translate-x-0.5'"
              ></span>
            </button>
            <span class="text-sm font-medium" :class="darkMode ? 'text-gray-200' : 'text-gray-700'">
              {{ formData.is_public ? $t("markdown.form.publicAccess") : $t("markdown.form.privateAccess") }}
            </span>
            <span class="text-xs" :class="darkMode ? 'text-gray-400' : 'text-gray-500'">
              {{ $t("markdown.form.publicAccessHelper") }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed } from "vue";
import { useI18n } from "vue-i18n";
import { IconChevronDown } from "@/components/icons";

const { t } = useI18n();
const showShareOptions = ref(false);

// Props
const props = defineProps({
  darkMode: {
    type: Boolean,
    default: false,
  },
  hasPermission: {
    type: Boolean,
    default: false,
  },
  isSubmitting: {
    type: Boolean,
    default: false,
  },
  savingStatus: {
    type: String,
    default: "",
  },
});

// Emits
const emit = defineEmits(["submit", "form-change"]);

// 表单数据
const formData = reactive({
  title: "",
  remark: "",
  customLink: "",
  password: "",
  expiry_time: "0",
  max_views: 0,
  is_public: true,
});

// 验证错误
const slugError = ref("");

// 当前过期策略摘要文本
const expirySummaryText = computed(() => {
  switch (String(formData.expiry_time)) {
    case "1":
      return `1 ${t("markdown.form.expiryHour")}`;
    case "24":
      return `1 ${t("markdown.form.expiryDay")}`;
    case "168":
      return `7 ${t("markdown.form.expiryDay")}`;
    case "720":
      return `30 ${t("markdown.form.expiryDay")}`;
    default:
      return t("markdown.form.expiryNever");
  }
});

// 验证自定义链接后缀格式
const validateCustomLink = () => {
  slugError.value = "";

  if (!formData.customLink) {
    emit("form-change", { ...formData, isValid: true });
    return true;
  }

  const slugRegex = /^[a-zA-Z0-9._-]+$/;
  if (!slugRegex.test(formData.customLink)) {
    slugError.value = t("markdown.validation.slugInvalid");
    showShareOptions.value = true;
    emit("form-change", { ...formData, isValid: false });
    return false;
  }

  emit("form-change", { ...formData, isValid: true });
  return true;
};

// 验证最大查看次数
const validateMaxViews = (event) => {
  const value = event.target.value;

  if (value < 0) {
    formData.max_views = 0;
    return;
  }

  if (value.toString().includes(".")) {
    formData.max_views = parseInt(value);
  }

  if (isNaN(value) || value === "") {
    formData.max_views = 0;
  } else {
    formData.max_views = parseInt(value);
  }

  emit("form-change", { ...formData, isValid: !slugError.value });
};

// 获取输入框样式
const getInputClasses = () => {
  return props.darkMode
    ? "bg-gray-800 border-gray-700 text-gray-100 focus:border-primary-600"
    : "bg-white border-gray-200 text-gray-900 focus:border-primary-500";
};

// 判断是否为错误消息
const isErrorMessage = (message) => {
  const errorKeywords = [
    t("markdown.messages.createFailed"),
    t("markdown.messages.linkOccupied"),
    t("common.noPermission"),
    t("markdown.messages.contentTooLarge"),
    t("markdown.messages.unknownError"),
    t("markdown.copyFailed"),
    "失败",
    "错误",
    "不能", // 保留中文关键词作为后备
  ];
  return errorKeywords.some((keyword) => message.includes(keyword));
};

// 处理表单提交
const handleSubmit = () => {
  if (!validateCustomLink()) {
    showShareOptions.value = true;
    return;
  }

  emit("submit", { ...formData });
};

// 重置表单
const resetForm = () => {
  formData.title = "";
  formData.remark = "";
  formData.customLink = "";
  formData.password = "";
  formData.expiry_time = "0";
  formData.max_views = 0;
  formData.is_public = true;
  slugError.value = "";
};

// 获取表单数据
const getFormData = () => {
  return { ...formData };
};

// 设置表单数据
const setFormData = (data) => {
  Object.assign(formData, data);
};

// 展开高级分享参数面板（供外部冲突报错时同步展开）
const expandShareOptions = () => {
  showShareOptions.value = true;
};

// 暴露方法
defineExpose({
  resetForm,
  getFormData,
  setFormData,
  validateCustomLink,
  expandShareOptions,
});
</script>

<style scoped>
/* 样式复用 src/style.css 全局令牌（.form-input / .form-label / .btn-primary） */
</style>
