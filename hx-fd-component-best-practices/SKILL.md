---
name: "hx-fd-component-best-practices"
description: "提供团队组件使用最佳实践规范,包括表单、表格、上传、图片预览、ContainView 页面容器、分页列表(ListView/PullToRefresh+InfiniteScroll)、聊天列表容器（ChatListView）等组件的使用模式。当用户询问组件使用规范、最佳实践或需要参考组件示例代码时调用。"
---

# 组件使用最佳实践助手

本技能提供团队前端组件使用的最佳实践规范,基于真实项目中的优秀示例代码总结而成。

**使用方式**: 根据用户的具体需求，使用 `view_file` 工具读取对应的文档文件，获取完整的代码示例和说明。

## 核心原则

1. **组件复用性**: 将通用逻辑抽取为独立子组件
2. **类型安全**: TypeScript 项目必须定义清晰的接口类型
3. **样式隔离**: 使用独立的 SCSS 文件管理组件样式
4. **表单验证**: 完整的表单验证规则和错误提示
5. **用户体验**: 合理的加载状态、错误处理和交互反馈

---

## 文档索引

> 📖 按需读取对应文档，避免一次性加载全部内容。

### 组件最佳实践

| 编号 | 组件 / 场景 | 文件路径 | 适用平台 |
|------|------------|---------|---------|
| 01  | **PC 端分页表格**（Form + Table + useAntdTable） | `docs/01-pc-table.md` | PC |
| 02  | **表单 + 上传组件**（Form + Upload + Form.List） | `docs/02-form-upload.md` | PC |
| 03  | **图片预览**（viewerjs） | `docs/03-image-preview.md` | PC |
| 04  | **模态框 + 表单**（Modal + Form） | `docs/04-modal-form.md` | PC |
| 05  | **标签页**（Tabs） | `docs/05-tabs.md` | 通用 |
| 06  | **Taro 页面容器**（ContainView + isFlex 规则） | `docs/06-containview-taro.md` | Taro 小程序 |
| 07  | **Taro 分页列表**（ListView + 下拉刷新 + 上拉加载） | `docs/07-listview-taro.md` | Taro 小程序 |
| 08  | **H5 分页列表**（PullToRefresh + InfiniteScroll） | `docs/08-listview-h5.md` | H5 |
| 09  | **通用规范 + 常见问题 + 性能优化** | `docs/09-general-rules.md` | 通用 |
| 010 |**聊天容器组件（ChatListView）**  | `docs/010-chat-listview.md`| 通用|

---

## 快速决策指南

**遇到以下关键词，读取对应文档**：

- "分页表格" / "useAntdTable" / "PC 表格" → `docs/01-pc-table.md`
- "上传" / "Upload" / "图片上传" → `docs/02-form-upload.md`
- "图片预览" / "viewer" / "缩放旋转" → `docs/03-image-preview.md`
- "模态框" / "Modal" / "弹窗表单" → `docs/04-modal-form.md`
- "标签页" / "Tabs" / "Tab 切换" → `docs/05-tabs.md`
- "ContainView" / "页面容器" / "isFlex" / "NavBar" → `docs/06-containview-taro.md`
- "ListView" / "小程序列表" / "下拉刷新小程序" → `docs/07-listview-taro.md`
- "PullToRefresh" / "InfiniteScroll" / "H5 列表" / "下拉刷新H5" → `docs/08-listview-h5.md`
- "命名规范" / "错误处理" / "性能优化" / "常见问题" → `docs/09-general-rules.md`
- "ChatListView" / "聊天容器" / "聊天列表" / "聊天容器列表" → `docs/010-chat-listview.md`

---

## 特别注意：ContainView + ListView 配合规则

> ⚠️ 这是 Taro 小程序开发中最容易踩坑的地方，优先记住！

- **`isFlex` 开启时** → ListView 必须被 `<View style={{ flex: 1 }}>` 包裹
- **`isFlex` 未开启时** → ListView 直接放在 ContainView 内，无需额外包裹

详细说明见 `docs/06-containview.md`

---

## 相关技能

- **hx-fd-scaffold**: 用于项目初始化
- **hx-fd-component-library**: 帮助选择和使用团队 UI 组件库
- **hx-fd-code-style**: 配置代码样式检查
- **hx-fd-troubleshooting**: 诊断和解决常见前端开发问题
- **hx-fd-interaction-standards**：团队前端交互规范，组件使用中涉及 loading 状态、表单提交、数据刷新等交互行为时应同步参考
