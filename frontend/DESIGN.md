# DESIGN.md — CloudPaste 前端视觉与交互规范

> 遵循先读规范、再改页面的原则；所有页面与公共组件均以此文档为一致基准，不在业务组件内写死魔术色值或随意圆角。

## 1. 真相源文件路径（Sources of Truth）

| 职责 | 文件路径 | 说明 |
| --- | --- | --- |
| 全局样式与基础组件类 | `src/style.css` | `@layer components` 定义 `.btn-primary` / `.btn-secondary` / `.form-input` / `.card` |
| 设计令牌与暗黑阴影 | `src/styles/design-tokens.js` | 圆角、间距、时长、elevation 语义变量 |
| Tailwind 主题与色板 | `tailwind.config.js` | `primary` / `custom-bg` / `custom-surface` / `explorer-*` 扩展 |
| 主题模式与提示框主题 | `src/composables/core/useThemeMode.js` / `src/styles/notivueTheme.js` | 统一维护 `html.dark` 与明暗切换 |
| 全局布局外壳 | `src/App.vue` | 顶栏导航、主体容器、页脚与全局浮层插槽 |
| 公共基础设施组件 | `src/components/common/` | 表格、分页、搜索、确认弹窗、分享链接框、编辑器 |
| 样板页面 | `src/modules/paste/editor/MarkdownEditorView.vue` / `src/modules/fs/MountExplorerView.vue` | 新页面外框留白与工具栏排布参照 |

## 2. 视觉基调与主题模式

- **整体风格**：极简克制的工具工作台（纯色画布 + 1px 细边框区隔层次，去除厚重卡片阴影、冗余悬浮球与非必要全屏表单摊铺）。
- **主题模式**：支持 `auto | light | dark` 三态（`html.dark` 驱动）；业务组件优先使用 `dark:` 变体或现有主题变量，禁止写死脱离体系的颜色。
- **字体与数字**：正文 `Inter` / 系统无衬线字体；路径、代码、容量、统计计数等统一使用 `tabular-nums`（`font-variant-numeric: tabular-nums`）。

## 3. 空间布局与几何层级

- **页面外框**：公开前台主工作区统一 `max-w-6xl mx-auto px-3 sm:px-6 pt-4 sm:pt-5`；导航顶栏 `h-14`，无厚重投影。
- **圆角递减阶梯**（收紧大圆角，禁用卡片使用 `rounded-2xl` 或工具按钮滥用 `rounded-full`）：
  - 外层大容器 / 抽屉 / 弹窗：`8px`（`rounded-lg`）
  - 内嵌面板 / 表格 / 卡片区块：`8px`（`rounded-lg`）或 `6px`（`rounded-md`）
  - 按钮 / 输入框 / 下拉框 / 页签：`6px`（`rounded-md`）
  - 状态标签 / 徽章 / 小开关：`4px`（`rounded`）
- **表面与层级**：
  - **静态表面**：`bg-white dark:bg-gray-900`（或 `bg-custom-surface`）搭配 `1px` 细边框 `border-gray-200 dark:border-gray-800`，不堆叠大阴影。
  - **浮动表面**（下拉菜单、Modal、Popover、右键菜单）：保留 `1px` 边框 + `shadow-lg` / `shadow-xl`。

## 4. 高信息密度收敛规范

1. **首屏主任务优先**：如「Markdown 编辑器」和「文件上传」底部的可选分享参数（备注、后缀、密码、过期时间、最大访问次数等），默认收敛为**可折叠的分享设置行**，仅在底部工具条展示核心摘要与主按钮，避免空表单摊满首屏。
2. **工具栏单层不重复**：文件浏览器桌面端操作集中在顶部栏与单行操作工具栏，禁止在桌面端右下角再重复悬浮竖排圆形按钮。
3. **空容器不占位**：元信息区（如文本分享页过期时间/查看次数）无数据时不渲染外框。

## 5. 交互与防崩坏红线

1. **防点击焦点残留**：交互按钮与链接统一使用 `focus-visible:ring-2`（禁止纯 `focus:ring-2` 导致鼠标点击残留框）。
2. **主次按钮克制**：同一视图区域最多 1 个 `primary` 实心主按钮，其余使用次级描边或文字按钮。
3. **文本防溢出**：文件名、分享链接、表格单元格统一 `truncate` / `break-all`，长列表支持骨架屏或局部加载而不整页闪烁。
