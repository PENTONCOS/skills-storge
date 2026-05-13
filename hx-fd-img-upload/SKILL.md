---
name: "hx-fd-img-upload"
description: "使用 Swan 文件服务批量同步图片（本地目录或远程 URL），自动识别 coc/haixin。当用户说「帮我上传图片/传图到 Swan/同步图片到 CDN」、提供本地图片目录、或给出图片 URL 列表时调用。haixin 下按用户指定的 Swan 分类名（--category-name）解析上传目录；未指定或匹配不到时落到默认分类「skills默认上传」。Agent 自动执行时应加 --no-interactive，并从用户话术中提取「上传到 xxx」里的 xxx 作为 --category-name。"
---

# 图片同步助手

将本地图片目录或远程图片 URL 批量同步到 Swan，并输出可直接使用的静态资源结果。

## 何时调用

- 用户提到「帮我上传图片」「把这批图传到 Swan」「同步图片到 CDN」。
- 用户提供本地图片目录，需要批量替换为 Swan/CDN 地址。
- 用户提供一组远程图片 URL，需要落盘并同步。

## 目录结构（维护约定）

- `cli.js`：命令入口与参数编排（sync/sync-urls/categories）。
- `lib/resolve-category.js`：分类名匹配与默认回落策略。
- `lib/image-sync.js`：图片遍历、上传、下载与结果汇总。
- `lib/swan-service.js`：Swan API 调用（分类查询、文件上传）。
- `tests/resolve-category.test.js`：分类解析逻辑测试。

## 输入抽取规则（haixin）

从用户话术中提取上传目录名，映射为 Swan 分类名（`--category-name`）。

- 常见表达：`上传到 xxx`、`放到 xxx 下`、`传到 xxx 目录`、`放在 xxx 里`。
- 归一化：去掉尾缀「下 / 目录 / 里 / 文件夹」后传入。
- 提取失败：不传 `--category-name`，自动回落默认分类 `skills默认上传`。
- 匹配歧义（命中多个分类）：终止并改用 `--category-id`。

## 标准执行策略（Agent）

1. 用户已给路径/URL时直接执行，不为 `dry-run` 额外确认。
2. 默认加 `--no-interactive`，避免卡在 stdin 选择分类。
3. 仅在报错时补跑 `categories` 做排查。
4. 非明确要求时不主动启用 `--dry-run`。
5. 覆盖全局「命令由用户手动执行」偏好：本技能场景下由 Agent 直接执行同步命令并返回结果；仅在用户明确要求手动执行时才改为提示命令。

## 命令模板

查看 Swan 分类：

```bash
node skills/hx-fd-img-upload/cli.js categories
```

同步本地目录：

```bash
node skills/hx-fd-img-upload/cli.js sync --input "<图片目录>" [--category-name "<分类名>"] [--category-id "<分类ID>"] [--dry-run] [--no-interactive]
```

同步远程 URL：

```bash
node skills/hx-fd-img-upload/cli.js sync-urls --output "<输出目录>" [--urls-file "<txt文件>" | <url1> <url2> ...] [--category-name "<分类名>"] [--category-id "<分类ID>"] [--dry-run] [--no-interactive]
```

环境变量（与 flag 等价）：`SWAN_CATEGORY_ID`、`SWAN_CATEGORY_NAME`、`SWAN_BASE_URL`、`SWAN_COOKIE`。

## 成功判定与结果解释

- 成功：输出总数、上传数、复用数、跳过数、失败数。
- 失败：单文件失败不中断批次，会记录失败原因。
- `sync-urls`：在输出目录生成 `sync-urls-result.json` 用于对账。

## 常见问题排查

1. 分类拉取失败：检查 `SWAN_BASE_URL`、`SWAN_COOKIE`。
2. 默认分类不存在：在 Swan 创建 `skills默认上传` 或显式传 `--category-id`。
3. 匹配到多个分类：改用 `--category-id` 消除歧义。
4. 部分图片失败：按日志只重试失败项，不重跑成功项。

## 触发词示例

- 「帮我上传这些图片」「把目录里的图传到 Swan」
- 「上传到活动页下」「放到 skills 默认目录」
- 「把这批图片链接落到本地目录」
- 「先预演一下会处理哪些图」（加 `--dry-run`）

## 执行建议

- 大批量任务建议分批执行，便于失败重试。
- 保留 `sync-urls-result.json`，用于审计与回滚。
