---
name: "hx-fd-code-review-frontend"
description: "当用户请求前端代码审查（针对 diff、PR、commit 或特定文件/代码块）时使用。重点关注行为回归、UX 破坏、全量交互规范审计、渲染问题、可访问性、性能和跨设备风险；输出按严重级别排序的问题，并附带证据。"
---

# 前端代码审查助手

用于在前端变更或现有代码评审中识别真实缺陷、交互违规与回归风险，避免仅停留在样式建议层面。

## 何时调用

在以下情况下调用此技能：
- 用户请求：review、code review、PR review、frontend review、前端审查、代码审查、PR 审查
- 输入包含：git diff、pull request、commit 范围、变更文件列表，**或用户直接提供/指向待审查的特定文件及代码段**
- 目标是：发现真实缺陷、交互规范违规和回归风险，而不是仅给样式建议

## 审查优先级

1. 正确性和用户可见行为
2. 可访问性与可用性
3. 性能与渲染稳定性
4. 安全性与 UI 流程中的数据暴露
5. 可维护性与可测试性

## 工作流程

1. 理解意图：功能目标、目标用户、预期行为
2. 按依赖顺序检查变更文件（data -> state -> view -> styling）
3. 识别并验证标准组件：如果 diff 中涉及 `ContainView`, `ListView`, `Form`, `Table`, `Upload`, `Modal`, `Tabs`, `PullToRefresh` 等核心组件，**必须**同步调用 `hx-fd-component-best-practices` 技能，通过 `view_file` 读取对应规范文档来审查用法是否符合最佳实践。
4. 验证行为变化：加载、空状态、错误状态和边界情况（同步参考 `hx-fd-interaction-standards`）
5. 检查移动端和响应式影响
6. 检查可访问性与键盘/读屏路径
7. 检查性能热点路径与重渲染原因
8. 输出按严重级别排序且带具体证据的问题

## 前端风险检查清单

- 组件使用：是否偏离 `hx-fd-component-best-practices` 中的标准模式（如 ContainView 的 `isFlex` 嵌套规则、ListView 的分页处理、Table 的 hooks 用法等）
- 交互行为：是否符合 `hx-fd-interaction-standards`（如加载状态的显示时机、列表刷新的平滑度、表单提交的反馈等）
- 行为：状态流转、陈旧状态、竞态条件、缺少清理
- 渲染：hydration 不匹配、布局偏移、闪烁、z-index 遮挡
- UX：流程断裂、可感知性弱、错误提示不清晰
- 可访问性：语义结构、label 关联、焦点顺序、对比度、ARIA 误用
- 性能：不必要重渲染、昂贵 effect、包体过大、图片/字体加载回归
- 兼容性：移动端断点、触控目标、浏览器 API 支持
- 安全：不安全 HTML 注入、URL 构造风险、客户端日志泄露 token
- 可观测性：缺少错误边界、失败场景缺少有效日志
- 测试：缺少对行为变更和边界场景的回归测试

## 严重级别

- S0：阻断生产的缺陷、重大安全问题，或严重数据丢失/暴露风险
- S1：高概率功能回归或重大 UX 破坏
- S2：中等风险、边界场景 bug、可访问性/性能问题
- S3：低风险优化或可维护性建议

## 必需输出格式

1. Findings（S0 -> S3）
2. 每条问题包含：
- Severity：S0/S1/S2/S3
- Location：path:line
- Issue：一句话问题描述
- Why it matters：具体影响
- Suggested fix：可执行修复方向
- Confidence：high/medium/low
3. Open Questions
4. Test Gaps
5. Summary（2-4 行）

## 护栏

- 强制对标规范：见到标准组件必须查阅 `hx-fd-component-best-practices`，见到交互变更必须查阅 `hx-fd-interaction-standards`，不得仅凭经验判断。
- 不要把纯样式建议作为主要输出
- 没有代码证据时不要给出确定性结论
- 不要把关键风险淹没在小问题里
- 如果上下文缺失，要明确写出假设

## 相关技能

- **hx-fd-interaction-standards**：团队前端交互规范，执行 UX 审查时应同步参考，用于判断页面交互行为是否符合团队规范。
- **hx-fd-component-best-practices**：团队组件使用最佳实践，当 diff 中出现标准组件时，**必须参考**。
- **hx-fd-coding-conventions**：编码约定（CSS 单位、样式规范），审查样式时参考。
