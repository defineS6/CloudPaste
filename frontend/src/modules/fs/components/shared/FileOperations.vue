<template>
  <div>
    <div class="flex flex-wrap items-center justify-between gap-2 py-1">
      <!-- 左侧操作按钮组 -->
      <div class="flex items-center gap-2">
        <!-- 上传文件按钮（主操作） -->
        <button
          v-if="!isVirtual"
          type="button"
          @click="openUploadFileDialog"
          class="inline-flex items-center justify-center p-2 sm:px-3 sm:py-1.5 rounded-md transition-colors duration-150 text-xs sm:text-sm font-medium bg-primary-600 hover:bg-primary-700 text-white focus:outline-none focus-visible:ring-2 focus-visible:ring-primary-500"
          :title="t('mount.operations.upload')"
        >
          <IconUpload size="sm" class="sm:mr-1.5" />
          <span class="hidden sm:inline">{{ t("mount.operations.upload") }}</span>
        </button>

        <!-- 新建文件夹按钮 -->
        <button
          v-if="!isVirtual"
          type="button"
          @click="createFolder"
          class="inline-flex items-center justify-center p-2 sm:px-3 sm:py-1.5 rounded-md border transition-colors duration-150 text-xs sm:text-sm font-medium focus:outline-none focus-visible:ring-2 focus-visible:ring-primary-500"
          :class="darkMode ? 'bg-gray-800 border-gray-700 hover:bg-gray-700 text-gray-200' : 'bg-white border-gray-200 hover:bg-gray-50 text-gray-700'"
          :title="t('mount.operations.createFolder')"
        >
          <IconFolderPlus size="sm" class="sm:mr-1.5" />
          <span class="hidden sm:inline">{{ t("mount.operations.createFolder") }}</span>
        </button>
      </div>

      <!-- 右侧视图操作按钮组 -->
      <div class="flex items-center gap-2">
        <!-- 文件篮按钮 -->
        <FileBasket :dark-mode="darkMode" @task-created="$emit('task-created', $event)" @show-message="$emit('show-message', $event)" />

        <!-- 任务管理按钮 -->
        <button
          type="button"
          @click="$emit('openTasksModal')"
          class="inline-flex items-center justify-center p-2 sm:px-3 sm:py-1.5 rounded-md border transition-colors duration-150 text-xs sm:text-sm font-medium focus:outline-none focus-visible:ring-2 focus-visible:ring-primary-500"
          :class="darkMode ? 'bg-gray-800 border-gray-700 hover:bg-gray-700 text-gray-200' : 'bg-white border-gray-200 hover:bg-gray-50 text-gray-700'"
          :title="t('mount.operations.tasks')"
        >
          <IconTaskList size="sm" class="sm:mr-1.5" />
          <span class="hidden sm:inline">{{ t("mount.operations.tasks") }}</span>
        </button>

        <!-- 视图切换按钮组 -->
        <div class="flex rounded-md overflow-hidden border" :class="darkMode ? 'border-gray-700' : 'border-gray-200'">
          <!-- 列表视图按钮 -->
          <button
            type="button"
            @click="changeViewMode('list')"
            class="inline-flex items-center px-2 py-1.5 transition-colors text-sm focus:outline-none focus-visible:ring-2 focus-visible:ring-primary-500"
            :class="[viewMode === 'list' ? (darkMode ? 'bg-gray-700 text-white' : 'bg-gray-100 text-gray-900') : darkMode ? 'bg-gray-800 text-gray-400 hover:text-gray-200' : 'bg-white text-gray-500 hover:text-gray-800']"
            :title="t('mount.viewModes.list')"
          >
            <IconList size="sm" />
          </button>

          <!-- 网格视图按钮 -->
          <button
            type="button"
            @click="changeViewMode('grid')"
            class="inline-flex items-center px-2 py-1.5 border-l transition-colors text-sm focus:outline-none focus-visible:ring-2 focus-visible:ring-primary-500"
            :class="[darkMode ? 'border-gray-700' : 'border-gray-200', viewMode === 'grid' ? (darkMode ? 'bg-gray-700 text-white' : 'bg-gray-100 text-gray-900') : darkMode ? 'bg-gray-800 text-gray-400 hover:text-gray-200' : 'bg-white text-gray-500 hover:text-gray-800']"
            :title="t('mount.viewModes.grid')"
          >
            <IconGrid size="sm" />
          </button>

          <!-- 图廊视图按钮 -->
          <button
            type="button"
            @click="changeViewMode('gallery')"
            class="inline-flex items-center px-2 py-1.5 border-l transition-colors text-sm focus:outline-none focus-visible:ring-2 focus-visible:ring-primary-500"
            :class="[
              darkMode ? 'border-gray-700' : 'border-gray-200',
              viewMode === 'gallery' ? (darkMode ? 'bg-gray-700 text-white' : 'bg-gray-100 text-gray-900') : darkMode ? 'bg-gray-800 text-gray-400 hover:text-gray-200' : 'bg-white text-gray-500 hover:text-gray-800',
            ]"
            :title="t('mount.viewModes.gallery')"
          >
            <IconGallery size="sm" />
          </button>
        </div>

        <!-- 刷新按钮 -->
        <button
          type="button"
          @click="$emit('refresh')"
          class="inline-flex items-center p-2 sm:px-2.5 sm:py-1.5 rounded-md border transition-colors text-sm font-medium focus:outline-none focus-visible:ring-2 focus-visible:ring-primary-500"
          :class="darkMode ? 'bg-gray-800 border-gray-700 hover:bg-gray-700 text-gray-300' : 'bg-white border-gray-200 hover:bg-gray-50 text-gray-600'"
          :title="t('mount.operations.refresh')"
        >
          <IconRefresh size="sm" />
        </button>  
      </div>
    </div>
  </div>
</template>

<script setup>
import { useI18n } from "vue-i18n";
import FileBasket from "./FileBasket.vue";
import {
  IconUpload,
  IconFolderPlus,
  IconTaskList,
  IconList,
  IconGrid,
  IconGallery,
  IconRefresh
} from '@/components/icons';

const { t } = useI18n();

const props = defineProps({
  currentPath: {
    type: String,
    required: true,
    default: "/",
  },
  isVirtual: {
    type: Boolean,
    default: false,
  },
  darkMode: {
    type: Boolean,
    default: false,
  },
  viewMode: {
    type: String,
    default: "list", // 'list' | 'grid' | 'gallery'
  },
});

const emit = defineEmits(["upload", "createFolder", "refresh", "changeViewMode", "openUploadModal", "openTasksModal", "task-created", "show-message"]);

// 视图模式切换
const changeViewMode = (mode) => {
  emit("changeViewMode", mode);
};

// 打开文件上传对话框
const openUploadFileDialog = () => {
  emit("openUploadModal");
};

// 新建文件夹
const createFolder = () => {
  emit("createFolder");
};
</script>

