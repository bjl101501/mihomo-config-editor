# 开发与维护指南（ARCHITECTURE.md）

本文档说明 `mihomo-config-editor.html` 的内部架构、核心数据流、YAML 解析/序列化边界以及后续新增字段或升级内核版本时的维护步骤。

---

## 1. 整体架构（单向数据流 DAG）

全文件为单 HTML 文件，内部脚本封装在独立 IIFE `(function () { "use strict"; ... })()` 中，严格遵循单向数据流，**严禁渲染函数之间互相调用**：

```text
用户交互 / 导入 YAML
        │
        ▼
  修改 state（数据层） + saveState() 写 localStorage
        │
        ▼
   refreshAll()（唯一顶层刷新入口）
        │
        ├── validateConfig()            ──► 计算层（只读 state，产出 issues / fieldErrors / 统计）
        ├── renderNavigation(v)         ──► 左侧主导航 + 二级快速定位 + 统计 + 备份提示
        ├── renderHealthSection(v)      ──► 右侧常驻配置校验与概览
        ├── renderGeneralPanel(v)       ──► 基础与入站 + 多入站监听器
        ├── renderDnsPanel(v)           ──► DNS 设置 + Hosts
        ├── renderTrafficPanel()        ──► 节点 / 策略组 / 代理集合 / 规则集合 / 路由规则 / 锚点模板
        └── renderExtraPanel()          ──► tunnels / sub-rules / 未识别字段 / 实时 YAML 预览
```

---

## 2. 核心状态结构 (`state`)

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `config` | `Object` | 解析后的 Mihomo 配置对象（导出时直接序列化此对象） |
| `fileName` | `string` | 当前加载的文件名 |
| `isSample` | `boolean` | 是否处于预置示例状态 |
| `activeTab` | `string` | 当前主模块：`general` / `dns` / `traffic` / `extra` |
| `trafficSubTab` | `string` | 策略组与集合子标签：`proxies` / `groups` / `proxy-providers` / `rule-providers` / `rules` / `anchors` |
| `extraSubTab` | `string` | 扩展页子标签：`unknown` / `preview` |
| `anchors` | `Object` | 从导入文件提取的锚点值表 `{ anchorName: value }` |
| `anchorUsage` | `Object` | 字段级锚点来源映射 `{ "proxy-groups.Proxy.proxies": ["pgr"], ... }` |
| `expandedGroups` / `expandedProxies` / `expandedProviders` / `expandedRuleProviders` / `expandedListeners` | `Object` | 各类小卡片展开状态 |
| `expandedSections` | `Object` | 全部未填大卡片的手动展开状态 |
| `activeUnsetFields` / `activeUnsetDns` | `Object` | 原地点击「+ 填写」展开的未填字段集合 |
| `pendingClearKey` | `string \| null` | 当前处于原地二次确认态的清除操作标识 |

持久化键名：`STORAGE_KEY = "wb_mihomo_config_v1"`（仅存 `config`、`fileName`、`isSample`、`parseWarnings`、`anchors`、`anchorUsage`、`updatedAt`）。

---

## 3. 内置 YAML 解析器与序列化器

为保证单文件零依赖、完全离线可用，编辑器内置了针对 Mihomo 配置优化的 YAML 解析器 `parseYaml(text)` 与序列化器 `dumpYaml(value, indent)`。

### 已支持语法
- 注释剥离（`stripInlineComment`）：严格遵循 YAML 规范——行首 `#` 或前有空白的 `#` 视为注释，保留 DoH/DoT URL 中的 `#Proxy`、`#h3=true` 等策略后缀。
- 映射与序列：支持任意空格缩进、同缩进子序列（如 `use:\n- company`）、Tab 缩进自动容错提示、文档分隔符 `---` / `...` 忽略。
- Flow 语法：单行与多行 `{ ... }`、`[ ... ]`（`collectMultilineFlow`），支持 Flow 内嵌套锚点与 `<<` 合并。
- 块标量：`|`、`|-`、`>`、`>-`（含序列内的 `- |` PEM 证书块）。
- 单值换行缩进标量（如官方配置 `client-fingerprint:\n  chrome`）。
- 双引号转义：支持 `\UXXXXXXXX`、`\uXXXX`（如国旗 Emoji）、`\n`、`\t`、`\"`、`\\`。
- YAML 锚点与合并：
  - `&anchor`（映射/数组/标量/块标量/列表项首字段/Flow 内部）
  - `*alias`（标量、数组/对象字面量内引用）
  - `<<: *a`、`<<: [*a, *b]`、多行 `<<:` 列表
  - `recordMergeFields()` 在后处理阶段将 `<<:` 拆解为具体字段级映射写入 `anchorUsage`，驱动 UI 仅锁定来自锚点的字段。

### 导出原则
- `dumpYaml(state.config, 0)` **只序列化 `state.config` 中实际存在的键**。
- 界面中显示内核默认参考值的未填写项，不会被写回 `state.config`，因此导出 YAML 时保证「原配置没有、用户未改就不写入」。
- `needsQuotes(str)` 自动处理含特殊字符、纯数字字符串、布尔关键词（`true`/`false`/`off`/`on`）及带前后空格的值，保证导出后可再次无损解析（round-trip 0 差异）。

---

## 4. 后续升级与扩展指南

### 4.1 跟进 Mihomo 新内核版本
1. 更新顶部徽标版本号：搜索 `参考内核 mihomo v` 修改版本号与 `title` 发布日期。
2. 对照新版官方文档新增顶层字段：
   - 将新顶层键加入 `KNOWN_TOP_KEYS`（否则该键会自动安全落入「保留的扩展字段」无损导出）。
   - 在 `GENERAL_SCHEMA` 对应分组中添加字段定义对象：
     ```js
     {
       key: "new-field",           // 顶层键名；嵌套字段写 "parent.child" 并配 nested: ["parent", "child"]
       label: "中文显示名",
       type: "bool" | "text" | "number" | "port" | "select" | "list",
       defaultVal: false,          // 可选：填写内核默认值后，未填时以灰虚线展示参考值且不导出；不填则原地折叠
       options: [{ value: "a", label: "说明" }], // type="select" 时必填
       placeholder: "示例值",
       desc: "详细中文说明（自动挂载到 ? 悬浮气泡）"
     }
     ```

### 4.2 新增校验规则
- 在 `validateConfig()` 中追加检测逻辑，向 `issues` 推入对象：
  ```js
  issues.push({
    level: "error" | "warning",
    tab: "general" | "dns" | "traffic" | "extra",
    title: "简短标题",
    msg: "具体原因与修复建议"
  });
  ```
- 若需在具体表单控件下方标红，同时给 `fieldErrors[fieldKey] = "错误说明"` 赋值。

### 4.3 新增协议或规则类型
- **出站代理协议**：在 `renderTrafficPanel()` 内的 `PROXY_TYPES` 数组追加协议名；如需专属表单控件，在对应条件分支添加字段并将字段名同步加入 `PROXY_COMMON_KEYS`（避免在底部高级 YAML 框重复出现）。
- **路由规则类型**：在顶部的 `RULE_TYPES` 数组中追加 `{ value, label, desc, hasPayload, ipRule }`。
- **字段 `?` 提示文案**：在 `extraHelpMap` 中按 `proxies` / `proxy-groups` / `proxy-providers` / `rule-providers` 分组补充键值说明，会自动注入到对应 `.field-label` 的 `?` 按钮上。

---

## 5. 发布前回归自检清单

每次修改代码后，建议使用 `bun` 或浏览器执行以下核对：

1. **语法与零外链**：提取 `<script>` 执行 `new Function(script)` 确认无语法错误；确认无任何外链 `<script src>` / `<link href>` / `@import`。
2. **DOM ID 完整性**：所有 `getElementById(...)` 在静态 HTML 或动态渲染片段中均有定义。
3. **无递归渲染环**：6 个 `render*` 函数彼此不直接互调，所有交互只通过 `refreshAll()` 刷新。
4. **隐私检查**：确认仓库内不包含任何个人订阅 URL、Token、UUID 或真实节点信息。
5. **官方配置 Round-Trip 测试**：导入 `MetaCubeX/mihomo` 官方 `docs/config.yaml`，验证顶层键解析 0 警告，导出再解析 0 差异。
