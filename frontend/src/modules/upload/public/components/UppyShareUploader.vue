<template>
  <div class="uppy-share-uploader">
    <!-- 上传模式选择 -->
    <UploadModeSelector
      v-model="uploadMode"
      :modes="uploadModes"
      :title="t('file.uploadMethod')"
      :dark-mode="darkMode"
      :disabled="isUploading"
    />

    <!-- 高级功能 -->
    <AdvancedPluginsPanel
      :plugins="mediaPlugins"
      :enabled-count="enabledPluginsCount"
      :title="t('file.advancedFeatures')"
      :enabled-count-template="t('file.enabledCount', { count: '{count}' })"
      :dark-mode="darkMode"
      @toggle-plugin="togglePlugin"
    />

    <!-- Uppy Dashboard 容器 -->
    <UppyDashboardContainer
      ref="uppyContainerRef"
      container-id="uppy-share-dashboard"
      :dark-mode="darkMode"
      :show-paste-hint="true"
      :paste-hint-prefix="t('file.pasteSupport')"
      :paste-key="t('file.pasteKey')"
      :paste-hint-suffix="t('file.pasteHint')"
      :max-file-size-hint="maxUploadBytes ? t('file.dragDropHint', { size: formatMaxFileSize() }) : ''"
    />

    <!-- 存储配置与分享操作区 -->
    <div class="mt-4 border-t pt-4 w-full" :class="darkMode ? 'border-gray-800' : 'border-gray-200'">
      <!-- 上传与校验错误提示 -->
      <div
        v-if="errorMessage"
        role="alert"
        class="mb-3 px-3 py-2 rounded-md border text-xs sm:text-sm flex items-center justify-between gap-2"
        :class="darkMode ? 'bg-red-900/30 border-red-800/70 text-red-200' : 'bg-red-50 border-red-200 text-red-700'"
      >
        <span class="min-w-0 break-words">{{ errorMessage }}</span>
        <button
          type="button"
          @click="errorMessage = ''"
          class="p-1 rounded hover:bg-black/5 dark:hover:bg-white/10 focus:outline-none focus-visible:ring-2 focus-visible:ring-red-500 flex-shrink-0"
          :aria-label="t('common.close')"
        >
          <IconClose size="xs" aria-hidden="true" />
        </button>
      </div>

      <!-- 存储配置与路径（高频必填保留在主视图） -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mb-3">
        <div class="flex flex-col">
          <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ t("file.storage") }}</label>
          <div class="relative">
            <select
              v-model="formData.storage_config_id"
              class="form-input appearance-none pr-8"
              :disabled="!storageConfigs.length || loading || isUploading"
              required
              @change="onStorageConfigChange"
            >
              <option value="" disabled selected>{{ storageConfigs.length ? t("file.selectStorage") : t("file.noStorage") }}</option>
              <option v-for="config in storageConfigs" :key="config.id" :value="config.id">{{ formatStorageOptionLabel(config) }}</option>
            </select>
            <div class="absolute inset-y-0 right-0 flex items-center pr-2.5 pointer-events-none">
              <IconChevronDown size="sm" :class="darkMode ? 'text-gray-400' : 'text-gray-500'" aria-hidden="true" />
            </div>
          </div>
        </div>

        <div class="flex flex-col">
          <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ t("file.path") }}</label>
          <input
            type="text"
            v-model="formData.path"
            class="form-input font-mono"
            :placeholder="t('file.pathPlaceholder')"
            :disabled="isUploading"
          />
        </div>
      </div>

      <!-- 紧凑底部控制栏：默认折叠分享可选参数，突出主操作 -->
      <div class="submit-section flex flex-wrap items-center justify-between gap-3 pt-1">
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
            <span>{{ t("file.shareSettings") }}</span>
            <IconChevronDown
              size="xs"
              class="transition-transform duration-150"
              :class="showShareOptions ? 'rotate-180' : ''"
              aria-hidden="true"
            />
          </button>

          <span
            class="inline-flex items-center px-2 py-0.5 rounded text-xs tabular-nums"
            :class="darkMode ? 'bg-gray-800 text-gray-400 border border-gray-700' : 'bg-gray-100 text-gray-600'"
          >
            {{ uploadExpirySummary }}
          </span>
          <span
            v-if="formData.password"
            class="inline-flex items-center px-2 py-0.5 rounded text-xs"
            :class="darkMode ? 'bg-primary-900/30 text-primary-300 border border-primary-800/50' : 'bg-primary-50 text-primary-700 border border-primary-200'"
          >
            {{ t("file.passwordProtection") }}
          </span>
          <span
            v-if="formData.slug && !isMultiFileUpload"
            class="inline-flex items-center px-2 py-0.5 rounded text-xs font-mono truncate max-w-[140px]"
            :class="darkMode ? 'bg-gray-800 text-gray-300 border border-gray-700' : 'bg-gray-100 text-gray-700'"
          >
            /{{ formData.slug }}
          </span>
        </div>

        <div class="flex items-center gap-2 ml-auto">
          <button
            v-if="isUploading"
            type="button"
            @click="cancelUpload"
            class="btn-secondary flex items-center justify-center hover:text-red-600 dark:hover:text-red-400"
          >
            <IconClose size="sm" class="mr-1" aria-hidden="true" />
            {{ t("file.cancel") }}
          </button>

          <button
            type="button"
            @click="startUpload"
            :disabled="!canStartUpload || isUploading || loading"
            class="btn-primary flex items-center justify-center min-w-[110px] disabled:opacity-50 disabled:cursor-not-allowed"
          >
            <IconRefresh v-if="isUploading" size="sm" class="animate-spin -ml-1 mr-2" aria-hidden="true" />
            {{ isUploading ? t("file.loading") : t("file.upload") }}
          </button>
        </div>
      </div>

      <!-- 可折叠的高级分享选项 -->
      <div
        v-show="showShareOptions"
        class="mt-3 p-3.5 sm:p-4 rounded-lg border"
        :class="darkMode ? 'bg-gray-900/40 border-gray-800' : 'bg-gray-50/70 border-gray-200'"
      >
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3">
          <div class="flex flex-col">
            <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ t("file.remark") }}</label>
            <input
              type="text"
              v-model="formData.remark"
              class="form-input"
              :placeholder="t('file.remarkPlaceholder')"
              :disabled="isUploading"
            />
          </div>

          <div class="flex flex-col">
            <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ t("file.customLink") }}</label>
            <input
              type="text"
              v-model="formData.slug"
              class="form-input font-mono"
              :class="slugError ? (darkMode ? '!border-red-500' : '!border-red-600') : ''"
              :placeholder="t('file.customLinkPlaceholder')"
              :disabled="isUploading || isMultiFileUpload"
              @input="validateCustomLink"
            />
            <p v-if="isMultiFileUpload" class="mt-1 text-xs text-gray-500 dark:text-gray-400">{{ t('file.multiFileSlugDisabled') }}</p>
            <p v-else-if="slugError" class="mt-1 text-xs text-red-600 dark:text-red-400">{{ slugError }}</p>
          </div>

          <div class="flex flex-col">
            <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ t("file.passwordProtection") }}</label>
            <input
              type="text"
              v-model="formData.password"
              class="form-input"
              :placeholder="t('file.passwordPlaceholder')"
              :disabled="isUploading"
            />
          </div>

          <div class="flex flex-col">
            <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ t("file.expireTime") }}</label>
            <select
              v-model="formData.expires_in"
              class="form-input"
              :disabled="isUploading"
            >
              <option value="1">{{ t("file.expireOptions.hour1") }}</option>
              <option value="24">{{ t("file.expireOptions.day1") }}</option>
              <option value="168">{{ t("file.expireOptions.day7") }}</option>
              <option value="720">{{ t("file.expireOptions.day30") }}</option>
              <option value="0">{{ t("file.expireOptions.never") }}</option>
            </select>
          </div>

          <div class="flex flex-col">
            <label class="form-label" :class="darkMode ? 'text-gray-300' : 'text-gray-700'">{{ t("file.maxViews") }}</label>
            <input
              type="number"
              v-model.number="formData.max_views"
              min="0"
              step="1"
              pattern="\d*"
              class="form-input tabular-nums"
              :placeholder="t('file.maxViewsPlaceholder')"
              :disabled="isUploading"
              @input="validateMaxViews"
            />
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onBeforeUnmount, nextTick } from "vue";
import { useI18n } from "vue-i18n";
import { IconChevronDown, IconClose, IconRefresh } from "@/components/icons";
import { createLogger } from "@/utils/logger.js";

import Dashboard from "@uppy/dashboard";

// 导入Uppy样式
import "@uppy/core/dist/style.min.css";
import "@uppy/dashboard/dist/style.min.css";

// 导入共享CSS
import "@/styles/uppy-dashboard.css";

// 导入共享Composables
import { useUppyCore, useUppyEvents, useUppyPaste, useUppyBackendProgress } from "@/composables/uppy";

// 导入共享UI组件
import UploadModeSelector from "@/components/uppy/UploadModeSelector.vue";
import AdvancedPluginsPanel from "@/components/uppy/AdvancedPluginsPanel.vue";
import UppyDashboardContainer from "@/components/uppy/UppyDashboardContainer.vue";

// 导入业务逻辑
import { resolveDriverByConfigId } from "@/modules/storage-core/drivers/registry.js";
import { useShareUploadController, useShareUploadDomain, useUploadService } from "@/modules/upload";
import { useShareSettingsForm } from "@/composables/upload/useShareSettingsForm.js";
// ⚠️ 性能：不要从 "@/modules/fileshare" 聚合入口导入
// 因为它会连带引入 FileView / FileManagementView 等大组件，导致上传页首屏 JS 体积暴涨。
import { useFileshareService } from "@/modules/fileshare/fileshareService.js";
import { createUppyPluginManager } from "@/modules/storage-core/uppy/UppyPluginManager.js";
import { formatFileSize } from "@/utils/fileUtils.js";
import { validateUrlInfo, fetchUrlContent } from "@/api/services/urlUploadService.js";

// 组件属性
const props = defineProps({
  darkMode: { type: Boolean, default: false },
  loading: { type: Boolean, default: false },
  isAdmin: { type: Boolean, default: false },
  storageConfigs: { type: Array, default: () => [] },
});

// 事件
const emit = defineEmits(["upload-success", "upload-error", "share-results"]);

// 国际化
const { locale, t } = useI18n();
const log = createLogger("UppyShareUploader");

// 使用Composables
const { uppyInstance, initializeUppy, destroyUppy, snapshotFiles, restoreFiles } = useUppyCore();
const { fileCount } = useUppyEvents({
  uppy: uppyInstance,
  onFileAdded: (file) => {
    if (maxUploadBytes.value && file?.size > maxUploadBytes.value) {
      errorMessage.value = t("file.maxSizeExceeded", { size: formatMaxFileSize() });
      try {
        uppyInstance.value.removeFile(file.id);
      } catch {}
      return;
    }
    errorMessage.value = "";
  },
  onFileRemoved: (file) => {
  },
  onRestrictionFailed: (file, error) => {
    log.warn("[UppyShareUploader] 文件未通过限制", file?.name, error);
    errorMessage.value = error?.message || t("file.maxSizeExceeded", { size: formatMaxFileSize() });
  },
  onError: (error) => {
    // 捕获Uppy系统错误，统一展示到错误区域
    const message = error?.message || t("file.messages.uploadFailed");
    errorMessage.value = message;
  },
});

useUppyPaste({
  uppy: uppyInstance,
  onPaste: (file) => {
  },
});

// 响应式数据
const uppyContainerRef = ref(null);
const uploadMode = ref("presigned");
const canUsePresignMode = ref(true);
const canUseStreamMode = ref(true);
const canUseFormMode = ref(true);
const errorMessage = ref("");
const isUploading = ref(false);
const showShareOptions = ref(false);
const mediaPlugins = ref([]);
const maxFileSizeMB = ref(100);
const maxUploadBytes = computed(() => (maxFileSizeMB.value > 0 ? maxFileSizeMB.value * 1024 * 1024 : null));

// 分享设置表单
const {
  formData,
  slugError,
  validateSlug,
  handleSlugInput,
  handleMaxViewsInput,
} = useShareSettingsForm();

const uploadExpirySummary = computed(() => {
  switch (String(formData.expires_in)) {
    case "1":
      return t("file.expireOptions.hour1");
    case "24":
      return t("file.expireOptions.day1");
    case "168":
      return t("file.expireOptions.day7");
    case "720":
      return t("file.expireOptions.day30");
    default:
      return t("file.expireOptions.never");
  }
});

// 分享上传领域服务
const { buildPayloadForFile, buildErrorDescriptor, summarizeUploadResults } = useShareUploadDomain();

// 上传通用服务
const { getMaxUploadSize } = useUploadService();

// 文件分享服务
const fileshareService = useFileshareService();

// 分享上传会话控制器
const { activeShareSession, createShareSession, createDirectShareSession, disposeShareSession } = useShareUploadController();

// 插件管理器实例
let pluginManager = null;

// Share 记录缓存
const shareRecordMap = new Map();
const pendingShareItems = ref([]);

// 当前存储配置
const currentStorageConfig = computed(() => {
  return props.storageConfigs.find(config => config.id === formData.storage_config_id);
});

// 上传模式配置
const uploadModes = computed(() => {
  const modes = [
    {
      value: "presigned",
      label: t("file.uploadModes.presigned"),
      modeLabel: t("file.uploadModes.presignedMode"),
      tooltip: t("file.uploadModes.presignedTooltip"),
      disabled: !canUsePresignMode.value || isUploading.value,
      disabledHint: !canUsePresignMode.value ? t("file.uploadModes.presignedOnly") : "",
    },
    {
      value: "stream",
      label: t("file.uploadModes.stream"),
      modeLabel: t("file.uploadModes.streamMode"),
      tooltip: t("file.uploadModes.streamTooltip"),
      disabled: !canUseStreamMode.value || isUploading.value,
    },
    {
      value: "form",
      label: t("file.uploadModes.form"),
      modeLabel: t("file.uploadModes.formMode"),
      tooltip: t("file.uploadModes.formTooltip"),
      disabled: !canUseFormMode.value || isUploading.value,
    },
  ];
  return modes;
});

// 是否可以使用预签名模式(仅S3支持)
watch(currentStorageConfig, (config) => {
  if (!config) {
    canUsePresignMode.value = false;
    canUseStreamMode.value = true;
    canUseFormMode.value = true;
    return;
  }
  const storageType = (config.storage_type || config.provider_type || "").toUpperCase();
  try {
    const driver = resolveDriverByConfigId(config.id);
    const driverType = (driver?.config?.storage_type || driver?.type || storageType || "").toUpperCase();
    const shareCaps = driver?.capabilities?.share || {};
    const allowPresign = shareCaps.presigned === true || shareCaps.presign === true || driverType === "S3";
    canUsePresignMode.value = allowPresign;
    canUseStreamMode.value = shareCaps.backendStream !== false;
    canUseFormMode.value = shareCaps.backendForm !== false;
  } catch (error) {
    log.warn("[UppyShareUploader] 解析驱动失败，使用存储类型回退", error);
    canUsePresignMode.value = storageType === "S3";
    // 兜底：未知驱动时不主动禁用流式/表单，避免“能用却被禁用”
    canUseStreamMode.value = true;
    canUseFormMode.value = true;
  }

  // 如果当前模式不可用，自动切换
  const pickFallback = () => {
    if (canUsePresignMode.value) return "presigned";
    if (canUseStreamMode.value) return "stream";
    if (canUseFormMode.value) return "form";
    return "stream";
  };

  if (uploadMode.value === "presigned" && !canUsePresignMode.value) uploadMode.value = pickFallback();
  if (uploadMode.value === "stream" && !canUseStreamMode.value) uploadMode.value = pickFallback();
  if (uploadMode.value === "form" && !canUseFormMode.value) uploadMode.value = pickFallback();
});

// 计算属性
const isMultiFileUpload = computed(() => fileCount.value > 1);
const canStartUpload = computed(() => {
  const basic = fileCount.value > 0 && !isUploading.value && !!formData.storage_config_id;
  if (!basic) return false;

  // 防呆：如果当前模式已被禁用，就不要允许“开始上传”
  if (uploadMode.value === "presigned") return canUsePresignMode.value === true;
  if (uploadMode.value === "stream") return canUseStreamMode.value === true;
  if (uploadMode.value === "form") return canUseFormMode.value === true;
  return false;
});

// 当自定义后缀出现校验错误时自动展开设置面板
watch(slugError, (err) => {
  if (err) {
    showShareOptions.value = true;
  }
});

const enabledPluginsCount = computed(() => {
  return pluginManager ? pluginManager.getEnabledPluginsCount() : 0;
});

const formatMaxFileSize = () => formatFileSize(maxUploadBytes.value || 0);
const {
  ensureUploadIdForFile,
  resetBackendProgressTracking,
  updateBrowserProgressState,
  startBackendProgressPolling,
} = useUppyBackendProgress({
  uppy: uppyInstance,
  isDirectMode: () => uploadMode.value === "stream",
});

// 加载最大上传大小
const loadMaxUploadSize = async () => {
  try {
    const size = await getMaxUploadSize();
    if (size) {
      maxFileSizeMB.value = size;
    }
  } catch (error) {
    log.warn("[UppyShareUploader] 获取最大上传大小失败", error);
  }
};

/**
 * 获取Dashboard插件配置
 */
const getDashboardConfig = () => ({
  inline: true,
  target: uppyContainerRef.value.container,
  theme: props.darkMode ? "dark" : "light",
  width: "100%",
  height: 400,
  showProgressDetails: true,
  showRemoveButtonAfterComplete: true,
  hideUploadButton: true,
  hidePauseResumeButton: false,
  proudlyDisplayPoweredByUppy: false,
  disableLocalFiles: false,
  metaFields: [
    {
      id: "name",
      name: t("file.fileName"),
      placeholder: t("file.customFilename"),
    },
  ],
  locale: {
    strings: {
      dataUploadedOfTotal: "%{complete} / %{total}",
    },
  },
});

/**
 * 切换插件状态
 */
const togglePlugin = (pluginKey) => {
  if (pluginManager) {
    pluginManager.togglePlugin(pluginKey);
    mediaPlugins.value = pluginManager.getPluginList();
    if (uppyInstance.value && !isUploading.value) {
      reinitUppy({ preserveFiles: true });
    }
  }
};

/**
 * 初始化Uppy实例
 */
const setupUppy = async ({ preserveFiles = false } = {}) => {
  try {
    const preservedFiles = preserveFiles ? snapshotFiles() : [];

    if (uppyInstance.value) {
      disposeShareSession(true);
      destroyUppy();
    }

    await initializeUppy({
      id: "uppy-share-uploader",
      locale: locale.value,
      maxFileSize: maxUploadBytes.value,
    });

    pluginManager = createUppyPluginManager(uppyInstance.value, locale.value);
    mediaPlugins.value = pluginManager.getPluginList();

    // 设置 URL 导入插件回调
    pluginManager.setUrlImportCallbacks({
      validateUrlInfo,
      fetchUrlContent,
    });

    uppyInstance.value.use(Dashboard, getDashboardConfig());
    await pluginManager.addPluginsToUppy();

    restoreFiles(preservedFiles);
  } catch (error) {
    log.error("[UppyShareUploader] 初始化失败:", error);
    errorMessage.value = t("file.messages.uploadFailed", { message: error.message });
  }
};

/**
 * 重新初始化Uppy
 */
const reinitUppy = (options) => {
  setupUppy(options);
};

/**
 * 格式化存储选项标签
 */
const formatStorageOptionLabel = (config) => {
  if (!config) return t("file.storage");
  const meta = config.provider_type || config.storage_type;
  return meta ? `${config.name} (${meta})` : config.name;
};

/**
 * 存储配置变更处理
 */
const onStorageConfigChange = () => {
  if (!canUsePresignMode.value && uploadMode.value === "presigned") {
    uploadMode.value = "stream";
  }
};

/**
 * 验证自定义链接
 */
const validateCustomLink = (event) => {
  handleSlugInput(event?.target?.value ?? formData.slug);
  return validateSlug();
};

// 多文件上传：禁用自定义后缀（slug），并在文件数变为 2+ 时自动清空
watch(
  () => fileCount.value,
  (count) => {
    if (count > 1 && formData.slug) {
      handleSlugInput('');
    }
  },
  { immediate: true },
);

/**
 * 验证最大查看次数
 */
const validateMaxViews = (event) => {
  handleMaxViewsInput(event?.target?.value ?? 0);
};

/**
 * 构建分享结果条目
 */
const buildShareResultEntry = (item) => {
  const meta = item?.meta || {};
  const cachedRecord = shareRecordMap.get(item?.id);
  const record = meta.shareRecord || cachedRecord;
  if (!record) return null;

  const slug = record.slug || meta.slug || item?.slug || null;
  if (!slug && !record.url) return null;

  const origin = typeof window !== "undefined" && window.location ? window.location.origin : "";
  let shareUrl = "";
  if (slug) {
    shareUrl = fileshareService.buildShareUrl({ slug }, origin);
  } else if (record.url) {
    shareUrl = record.url.startsWith("http") || !origin ? record.url : `${origin.replace(/\/$/,"")}${record.url}`;
  }

  // 预览与下载统一依赖 Link JSON + share URL：
  // - 预览：优先使用 fileshareService 基于 Link JSON 构造的 previewUrl，其次退回分享页
  // - 下载：基于 Link JSON 构造的 downloadUrl；downloadUrl=null 时无下载入口
  const previewUrl = fileshareService.getPermanentPreviewUrl(record) || shareUrl;
  const downloadUrl = fileshareService.getPermanentDownloadUrl(record);

  return {
    id: record.id || meta.fileId || item?.id || slug,
    filename: record.filename || meta.filename || item?.name || slug || "file",
    slug,
    shareUrl,
    previewUrl,
    downloadUrl,
    password: meta.password || null,
    expiresAt: record.expires_at || record.expiresAt || null,
  };
};

/**
 * 提取分享结果
 */
const extractShareResults = (uploadResults = []) => {
  const normalized = uploadResults.map((item) => {
    const entry = buildShareResultEntry(item);
    return entry;
  });
  return normalized.filter((entry) => entry && entry.shareUrl);
};

/**
 * 刷新待处理的分享结果
 */
const flushPendingShareResults = () => {
  if (!pendingShareItems.value.length) return;
  const ready = [];
  const waiting = [];

  pendingShareItems.value.forEach((item) => {
    const entry = buildShareResultEntry(item);
    if (entry) {
      ready.push(entry);
      if (item?.id) {
        shareRecordMap.delete(item.id);
      }
    } else {
      waiting.push(item);
    }
  });

  if (!ready.length) {
    pendingShareItems.value = waiting;
    return;
  }

  emit("share-results", ready);
  pendingShareItems.value = waiting;
  if (!waiting.length) {
    shareRecordMap.clear();
  }
};

/**
 * 重置分享缓存
 */
const resetShareCaches = () => {
  shareRecordMap.clear();
  pendingShareItems.value = [];
};

/**
 * 处理单次上传会话完成回调（预签名模式与直传模式共用）
 */
const handleSessionComplete = (result) => {
  const failedDescriptors = (result?.failed || []).map((item) =>
    buildErrorDescriptor(item?.error || new Error(t("file.messages.uploadFailed")))
  );
  const uploadResults = result?.successful || [];
  pendingShareItems.value = uploadResults;
  const normalizedShareResults = extractShareResults(uploadResults);
  const summary = summarizeUploadResults({
    errors: failedDescriptors,
    uploadResults,
    totalFiles: uppyInstance.value.getFiles().length,
  });

  if (normalizedShareResults.length) {
    emit("share-results", normalizedShareResults);
    resetShareCaches();
  }

  flushPendingShareResults();

  if (summary) {
    if (summary.kind === "error") {
      const msg = summary.message || "";
      if (formData.slug && /占用|slug|suffix|链接|taken|exists|conflict/i.test(msg)) {
        showShareOptions.value = true;
      }
      errorMessage.value = msg;
      emit("upload-error", new Error(msg));
    } else if (summary.kind === "success") {
      emit("upload-success", uploadResults);
      formData.slug = "";
      formData.remark = "";
      formData.password = "";

      // 清理成功的文件
      setTimeout(() => {
        if (uppyInstance.value) {
          uppyInstance.value.clear();
        }
      }, 3000);
    }
  }

  disposeShareSession();
};

/**
 * 开始上传
 */
const startUpload = async () => {
  if (!uppyInstance.value || !canStartUpload.value || isUploading.value) {
    return;
  }

  // 多文件上传时强制禁用自定义后缀
  if (isMultiFileUpload.value && formData.slug) {
    handleSlugInput('');
  }

  // 前置检查
  if (!formData.storage_config_id) {
    errorMessage.value = t("file.messages.noStorageConfig");
    return;
  }
  if (Number(formData.max_views) < 0) {
    showShareOptions.value = true;
    errorMessage.value = t("file.messages.negativeMaxViews");
    return;
  }
  if (!isMultiFileUpload.value && formData.slug && !validateSlug()) {
    showShareOptions.value = true;
    errorMessage.value = slugError.value;
    return;
  }

  try {
    resetBackendProgressTracking();
    errorMessage.value = "";
    isUploading.value = true;

    disposeShareSession();
    emit("share-results", []);
    resetShareCaches();

    const basePayload = buildPayloadForFile(
      isMultiFileUpload.value ? { ...formData, slug: '' } : formData,
    );

    let session;
    if (uploadMode.value === "presigned" && canUsePresignMode.value) {
      // 预签名模式：沿用现有单请求直传 + commit 流程
      session = createShareSession({
        payload: {
          ...basePayload,
        },
        uppy: uppyInstance.value,
        events: {
          onProgress: (progress) => {
            if (progress) {
              updateBrowserProgressState(progress);
            }
          },
          onError: ({ file, error }) => {
            log.error("[UppyShareUploader] 上传错误:", file?.name, error);
            errorMessage.value = error?.message || t("file.messages.uploadFailed");
          }, 
          onComplete: handleSessionComplete,
          onShareRecord: ({ file, shareRecord }) => {
            if (file?.id && shareRecord) {
              shareRecordMap.set(file.id, shareRecord);
            }
            flushPendingShareResults();
          },
        },
      });
    } else {
      // 直传分享模式：根据 uploadMode 决定流式 / 表单
      session = createDirectShareSession({
        payload: {
          ...basePayload,
        },
        shareMode: uploadMode.value,
        uppy: uppyInstance.value,
        events: {
        onProgress: (progress) => {
          if (progress) {
            updateBrowserProgressState(progress);
          }
        },
        onError: ({ file, error }) => {
          log.error("[UppyShareUploader] 上传错误:", file?.name, error);
          errorMessage.value = error?.message || t("file.messages.uploadFailed");
        },
        onComplete: handleSessionComplete,
        onShareRecord: ({ file, shareRecord }) => {
          if (file?.id && shareRecord) {
            shareRecordMap.set(file.id, shareRecord);
          }
          flushPendingShareResults();
        },
      }});
    }

    if (uploadMode.value === "stream") {
      try {
        uppyInstance.value.getFiles().forEach((file) => ensureUploadIdForFile(file));
      } catch {}
      startBackendProgressPolling();
    }

    await session.start();
  } catch (error) {
    log.error("[UppyShareUploader] 上传失败", error);
    errorMessage.value = error.message || t("file.messages.uploadFailed");
    emit("upload-error", error);
    disposeShareSession();
  } finally {
    resetBackendProgressTracking();
    isUploading.value = false;
  }
};

/**
 * 取消上传
 */
const cancelUpload = () => {
  if (!isUploading.value && !activeShareSession.value) return;
  try {
    activeShareSession.value?.cancel?.();
  } catch {}
  isUploading.value = false;
  errorMessage.value = t("file.cancelAllMessage");
  resetBackendProgressTracking();
  disposeShareSession();
};

// 监听上传模式变化，重新初始化 Uppy（确保清理旧插件）
watch(
  () => uploadMode.value,
  () => {
    if (uppyInstance.value && !isUploading.value) {
      reinitUppy({ preserveFiles: true });
    }
  }
);

// 监听暗色模式变化
watch(
  () => props.darkMode,
  async () => {
    if (uppyInstance.value) {
      resetBackendProgressTracking();
      await setupUppy();
    }
  }
);

// 监听语言变化
watch(
  () => locale.value,
  () => {
    if (pluginManager) {
      pluginManager.updateLocale(locale.value);
      mediaPlugins.value = pluginManager.getPluginList();
    }
    if (uppyInstance.value && !isUploading.value) {
      resetBackendProgressTracking();
      reinitUppy({ preserveFiles: true });
    }
  }
);

// 生命周期
onMounted(async () => {
  await nextTick();
  await loadMaxUploadSize();
  await setupUppy();
});

onBeforeUnmount(() => {
  destroyUppy();
  resetBackendProgressTracking();
  disposeShareSession(true);
});
</script>

<style scoped>
/* 组件特有样式 */
</style>
