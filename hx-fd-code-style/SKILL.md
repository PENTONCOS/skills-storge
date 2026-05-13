---
name: "hx-fd-code-style"
description: "配置和管理前端代码样式（ESLint/Stylelint）。当用户询问如何设置代码检查、检查代码质量、修复样式问题或配置 eslint 时调用。"
---

# 前端代码样式助手

帮助开发者使用团队的 ESLint 和 Stylelint 配置来配置和管理前端代码样式。

## 何时调用

在以下情况下调用此技能：
- 用户询问如何设置代码样式/检查
- 用户需要配置 ESLint 或 Stylelint
- 用户想要检查代码质量
- 用户询问如何修复代码样式问题
- 用户提到 "代码规范"
- 用户需要为新项目添加检查
- 用户想要运行代码检查

## 支持的配置

### JavaScript 项目
- **@aistarfish/eslint-config/base** - 基础 JavaScript 配置

### React 项目
- **@aistarfish/eslint-config/react** - React 专用配置

### TypeScript 项目
- **@aistarfish/eslint-config/typescript** - TypeScript 配置

### Vue 项目
- **@aistarfish/eslint-config/vue** - Vue 专用配置

### Taro 项目
- **@aistarfish/eslint-config/taro** - Taro 小程序配置

### 样式文件
- **@aistarfish/eslint-config/style** - Stylelint 配置

## 工作流程

### 步骤 1：检测项目类型

检查项目：
- package.json 依赖（react, vue, @tarojs, typescript）
- 文件扩展名（.js, .jsx, .ts, .tsx, .vue）
- 框架使用情况

### 步骤 2：安装配置包

```bash
npm install @aistarfish/eslint-config --save-dev
```

### 步骤 3：创建配置文件

#### ESLint 配置（.eslintrc.js）

**基础 JavaScript：**
```javascript
module.exports = {
  extends: ['@aistarfish/eslint-config']
};
```

**React 项目：**
```javascript
module.exports = {
  extends: ['@aistarfish/eslint-config/react']
};
```

**TypeScript 项目：**
```javascript
module.exports = {
  extends: ['@aistarfish/eslint-config/typescript']
};
```

**Vue 项目：**
```javascript
module.exports = {
  extends: ['@aistarfish/eslint-config/vue']
};
```

**Taro 项目：**
```javascript
module.exports = {
  extends: ['@aistarfish/eslint-config/taro']
};
```

**React + TypeScript：**
```javascript
module.exports = {
  extends: [
    '@aistarfish/eslint-config/base',
    '@aistarfish/eslint-config/react',
    '@aistarfish/eslint-config/typescript'
  ],
  parser: '@typescript-eslint/parser',
  parserOptions: {
    ecmaVersion: 2022,
    sourceType: 'module',
    ecmaFeatures: {
      jsx: true
    },
    project: './tsconfig.json'
  }
};
```

#### Stylelint 配置（.stylelintrc.js）

```javascript
module.exports = {
  extends: ['@aistarfish/eslint-config/style']
};
```

### 步骤 4：创建忽略文件

#### .eslintignore
```
node_modules/
dist/
build/
*.min.js
*.config.js
coverage/
```

#### .stylelintignore
```
node_modules/
dist/
build/
*.min.css
```

### 步骤 5：添加脚本到 package.json

```json
{
  "scripts": {
    "lint": "eslint src/",
    "lint:fix": "eslint src/ --fix",
    "lint:style": "stylelint \"src/**/*.{css,scss,less}\"",
    "lint:style:fix": "stylelint \"src/**/*.{css,scss,less}\" --fix",
    "lint:all": "npm run lint && npm run lint:style",
    "lint:all:fix": "npm run lint:fix && npm run lint:style:fix"
  }
}
```

### 步骤 6：运行代码检查

**检查 JavaScript/TypeScript：**
```bash
npm run lint
```

**检查样式：**
```bash
npm run lint:style
```

**检查全部：**
```bash
npm run lint:all
```

### 步骤 7：自动修复问题

**修复 JavaScript/TypeScript：**
```bash
npm run lint:fix
```

**修复样式：**
```bash
npm run lint:style:fix
```

**修复全部：**
```bash
npm run lint:all:fix
```

### 步骤 8：检查包版本

```bash
npx checkPackageVersion
```

此工具检查所有依赖是否满足版本要求。

## 配置详情

### 基础配置规则

包含的关键规则：
- **curly**：多行语句必须使用大括号
- **no-console**：警告 console 使用
- **no-debugger**：禁止 debugger
- **no-var**：禁止 var（使用 const/let）
- **no-unused-vars**：检查未使用的变量
- **comma-dangle**：多行中要求尾随逗号
- **quotes**：使用单引号
- **indent**：2 空格缩进
- **max-len**：最大行长度 108

### React 配置规则

包含的关键规则：
- **jsx-quotes**：JSX 使用双引号
- **react-hooks/exhaustive-deps**：警告不完整的依赖
- **react-hooks/rules-of-hooks**：强制 Hooks 规则
- **react/jsx-filename-extension**：限制文件扩展名（.jsx, .tsx）
- **react/jsx-indent**：JSX 缩进 2 空格
- **react/jsx-no-bind**：禁止 JSX 中的 bind（允许箭头函数）
- **react/prop-types**：不要求（已禁用）
- **react/no-danger**：允许 dangerouslySetInnerHTML（已禁用）

### TypeScript 配置规则

包含的关键规则：
- **@typescript-eslint/no-unused-vars**：检查未使用的变量
- **@typescript-eslint/indent**：2 空格缩进
- **@typescript-eslint/ban-types**：禁止特定类型
- **@typescript-eslint/ban-ts-comment**：警告 @ts-ignore 使用
- **camelcase**：已禁用（使用 TS camelcase 代替）

### Vue 配置规则

扩展多个 Vue 插件：
- **standard**
- **plugin:vue/base**
- **plugin:vue/essential**
- **plugin:vue/recommended**
- **plugin:vue/strongly-recommended**

### Taro 配置规则

包含的关键规则：
- **react-hooks/exhaustive-deps**：强制完整依赖
- **react-hooks/rules-of-hooks**：强制 Hooks 规则
- **react/jsx-uses-react**：关闭（React 导入检查）
- **react/react-in-jsx-scope**：关闭（React 必须被导入）
- **react/no-multi-comp**：允许多个组件

### Stylelint 配置规则

包含的关键规则：
- **font-family-no-missing-generic-family-keyword**：null
- **selector-pseudo-class-no-unknown**：null
- **unit-case**：null
- **no-descending-specificity**：null
- **at-rule-no-unknown**：null
- **no-invalid-double-slash-comments**：null
- **color-function-notation**：legacy
- **alpha-value-notation**：number

## 全局变量

配置包含以下全局变量：
- `wx` - 微信小程序 API
- `WeixinJSBridge` - 微信 JSBridge
- `Image` - Image 对象
- `Location` - Location 对象
- `System` - System 对象
- `medusa` - medusa 对象
- `pdfjsLib` - PDF.js 库

## 常见使用场景

### 使用场景 1：新项目设置

```bash
# 1. 安装配置
npm install @aistarfish/eslint-config --save-dev

# 2. 创建 .eslintrc.js
cat > .eslintrc.js << EOF
module.exports = {
  extends: ['@aistarfish/eslint-config/react']
};
EOF

# 3. 创建 .stylelintrc.js
cat > .stylelintrc.js << EOF
module.exports = {
  extends: ['@aistarfish/eslint-config/style']
};
EOF

# 4. 添加脚本到 package.json
npm pkg set scripts.lint="eslint src/"
npm pkg set scripts.lint:fix="eslint src/ --fix"

# 5. 运行检查
npm run lint
```

### 使用场景 2：修复代码样式问题

```bash
# 检查问题
npm run lint

# 自动修复
npm run lint:fix

# 如果问题仍然存在，根据错误消息手动修复
```

### 使用场景 3：自定义规则

```javascript
module.exports = {
  extends: ['@aistarfish/eslint-config/react'],
  rules: {
    'no-console': 'off',           // 禁用 console 警告
    'max-len': ['error', {          // 自定义最大行长度
      code: 120
    }],
    'react/jsx-props-no-spreading': 'off'  // 禁用特定规则
  }
};
```

### 使用场景 4：忽略特定文件

**在 .eslintignore 中：**
```
src/legacy/
src/vendor/
```

**在 .stylelintignore 中：**
```
src/styles/vendor/
```

### 使用场景 5：提交前钩子

```json
{
  "husky": {
    "hooks": {
      "pre-commit": "npm run lint:all:fix"
    }
  }
}
```

## 故障排除

### 未找到 ESLint

**解决方案**：确保已安装 ESLint：
```bash
npm install eslint --save-dev
```

### 解析器错误

**解决方案**：安装所需的解析器：
```bash
# 对于 TypeScript
npm install @typescript-eslint/parser --save-dev

# 对于 Babel
npm install @babel/eslint-parser --save-dev
```

### 未找到插件

**解决方案**：安装所需的插件：
```bash
npm install eslint-plugin-react eslint-plugin-react-hooks --save-dev
```

### 未找到 Stylelint

**解决方案**：安装 Stylelint：
```bash
npm install stylelint --save-dev
```

### 错误过多

**解决方案**：
1. 运行自动修复：`npm run lint:fix`
2. 在 .eslintignore 中忽略特定文件
3. 在配置中禁用特定规则
4. 逐步修复问题

### 版本冲突

**解决方案**：检查包版本：
```bash
npx checkPackageVersion
```

## 最佳实践

1. **尽早安装**：在项目开始时设置检查
2. **频繁运行**：在开发过程中检查代码样式
3. **自动修复**：使用 `--fix` 标志自动修复问题
4. **明智自定义**：仅在必要时覆盖规则
5. **选择性忽略**：使用忽略文件处理生成的代码
6. **提交前钩子**：使用 Husky 在提交前捕获问题
7. **CI/CD 集成**：在 CI/CD 流水线中运行检查
8. **团队一致性**：在团队项目中使用相同的配置

## 编辑器集成

### VS Code

安装扩展：
- ESLint
- Stylelint

添加到 .vscode/settings.json：
```json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true,
    "source.fixAll.stylelint": true
  },
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact",
    "vue"
  ]
}
```

### WebStorm

- 在设置中启用 ESLint 和 Stylelint
- 配置在保存时运行
- 使用内置的自动修复

## 相关技能

- **hx-fd-scaffold**：用于带有检查的前端项目初始化
- **hx-fd-tracking**：用于前端数据埋点（可能与检查交互）
- **hx-fd-coding-conventions**：前端编码前置条件与项目级约定（如 H5 CSS 单位规范）
