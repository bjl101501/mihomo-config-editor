# Mihomo 配置台 · 可视化配置文件编辑器

面向非技术用户的 [Mihomo (Clash Meta)](https://github.com/MetaCubeX/mihomo) 单文件可视化配置文件编辑器，参考官方文档 [虚空终端 Docs（wiki.metacubex.one/config/）](https://wiki.metacubex.one/config/) 与内核 `v1.19.35` 配置规范设计。

- **单文件、零依赖、离线可用**：仅需一个 `mihomo-config-editor.html`，全部 HTML / CSS / JS / SVG 图标均内联，无需构建工具、无需后端、不上传任何配置到远端服务器。
- **纯本地处理与隐私安全**：配置文件解析、编辑、校验与导出全部在浏览器本地完成，支持 JSON 工作台快照备份与恢复。
- **无损保留原配置**：未单独建模的扩展字段或自定义锚点模板键均完整保留，导出时不破坏原有配置结构；未填写的默认参考项不会误写入导出的 YAML。

---

## 核心功能

### 1. 四大编辑模块 + 右侧常驻配置校验（三栏布局）
- **基础与入站**：入站端口与局域网、认证账号、核心运行与性能、外部控制与面板（API / CORS / `profile`）、TLS 与实验性配置、TUN 虚拟网卡、域名嗅探（`sniffer`）与 NTP、GEO / LightGBM 数据库与外部资源、多入站监听器（`listeners`，支持 20 种类型）。
- **DNS 设置**：DNS 核心开关与模式、上游 DNS 服务器列表（支持 `udp`/`tcp`/`tls`/`https`/`quic`/`dhcp`/`system`/`rcode` 及 `#策略` 后缀）、`nameserver-policy`、`fallback-filter`、自定义 `hosts`。
- **策略组与集合**（6 个子标签页）：
  - **代理节点 (`proxies`)**：支持 27 种出站协议类型，常见协议（`ss`/`ssr`/`vmess`/`vless`/`trojan`/`hysteria`/`hysteria2`/`tuic`/`wireguard`/`socks5`/`http`/`snell`/`anytls`/`ssh`）提供动态专属表单，高级字段（`plugin-opts`/`reality-opts`/`ws-opts`/`grpc-opts` 等）保留可编辑；重命名自动同步策略组引用。
  - **策略组 (`proxy-groups`)**：支持 `select` / `url-test` / `fallback` / `load-balance` / `smart` / `relay`，支持勾选 `use`（代理集合）与 `proxies`（节点/子策略组）、正则筛选、4 项布尔开关（清晰展示开/关状态）。
  - **代理集合 (`proxy-providers`)**：支持 `http` / `file` / `inline`、`health-check`、`override`、`header`、`payload`；重命名同步更新策略组 `use`。
  - **规则集合 (`rule-providers`)**：支持 `http` / `file` / `inline`、`domain` / `ipcidr` / `classical`、`yaml` / `text` / `mrs`；重命名同步更新规则 `RULE-SET`。
  - **路由规则 (`rules`)**：表格化增删改、关键词筛选、上下调整优先级（新增自动插入 `MATCH` 之前）、`RULE-SET` 下拉联动、`no-resolve` 开关。
  - **锚点模板 (`&/*`)**：可视化编辑 YAML 锚点，保存后自动同步更新全部引用项，支持新建与一键批量套用。
- **扩展与预览**：展示 `tunnels`、`sub-rules` 及任意未识别/自定义顶层字段；提供实时 YAML 预览、一键复制与下载导出。
- **右侧常驻校验栏**：实时检测端口越界与冲突（支持一键解决）、API `0.0.0.0` 无密钥警告、URL / CIDR 格式、`prefer-h3` 与 `respect-rules` 冲突、`mrs` + `classical` 非法组合、`use` / `RULE-SET` / `SUB-RULE` 悬空引用、`MATCH` 位置与缺失检查。

### 2. 面向非技术用户的交互设计
- **三态清晰区分**：
  - **已填写**：白底实线 + 蓝色加粗标题 + `已填写` 蓝标 + 红色「清除」按钮（原地二次确认，不弹窗）。
  - **未填写（有内核默认值）**：灰底虚线 + 灰色标题 + `未填写` 虚线标 + 淡色默认开关，明确标注「导出不包含（默认参考：…）」。
  - **未填写（无默认值）**：原地折叠只保留紧凑标题行，点击 `+ 填写` 原地展开并聚焦，不跳动页面。
  - **全部未填的大分组**：默认自动折叠，仅保留彩色标题栏与「全部未填」标记，点击标题栏或导航即可展开。
- **锚点字段级精准锁定**：
  - 解析器支持 `&anchor`、`*alias`、`<<: *a`、`<<: [*a, *b]`、多行 Flow 映射/列表、同缩进序列与 Unicode `\UXXXXXXXX` 转义。
  - 无论是单字段引用还是 `<<:` 合并继承，仅锁定真正来自锚点的具体字段（淡紫底 + 紫色标题 + 锚点跳转徽标），同卡片其余字段保持可编辑；每个锁定字段均可一键「启用独立编辑」解除引用，或跳转到「锚点模板」修改并同步全部引用。
- **悬浮 `?` 详细说明**：悬停或点击任意字段旁的 `?` 图标，在按钮旁显示轻量气泡说明，不弹窗打断操作。
- **快速定位导航**：左侧边栏动态展示当前模块的分组与小项直达列表；支持 PC 桌面三栏与移动端单列自适应。

---

## 快速使用

1. 直接用现代浏览器（Chrome / Edge / Safari / Firefox）打开 `mihomo-config-editor.html`，或部署到 GitHub Pages / 任意静态托管站点。
2. 点击 **「上传配置文件」**（或拖放 `.yaml` / `.yml` / `.txt` / `.conf` 文件，或点 **「粘贴 YAML 文本」**）。
3. 在表单中修改配置，右侧实时查看校验结果。
4. 点击右上角 **「导出配置 YAML」** 下载编辑后的配置文件；如需保存工作台草稿快照，可使用 **「导出 JSON」** / **「导入恢复」**。

---

## 仓库目录建议

发布到 GitHub 时，建议仅提交以下公开文件（**切勿提交包含真实订阅链接、密码或 Token 的个人配置文件**）：

```text
.
├── mihomo-config-editor.html   # 主程序（单文件完整应用，可直接改名或复制为 index.html 用于 GitHub Pages）
├── README.md                   # 项目说明与使用指南
├── ARCHITECTURE.md             # 代码架构、模块定位与后续二次开发/升级指南
└── .gitignore                  # 忽略本地测试配置与隐私文件
```

### 发布到 GitHub Pages（可选）
如需直接提供在线免安装访问链接：
1. 将 `mihomo-config-editor.html` 复制一份为 `index.html`（或直接重命名为 `index.html`）。
2. 在 GitHub 仓库中打开 **Settings → Pages**，Source 选择 **Deploy from a branch**，分支选 `main`、目录选 `/ (root)`，保存后即可通过 `https://<你的用户名>.github.io/<仓库名>/` 访问。

---

## 已知限制与注意事项

1. **YAML 注释不保留**：内置纯前端解析器会准确过滤 `#` 注释行与行尾注释，但导出时重新序列化 YAML，**不会保留原文件中的注释文本**；请保留原文件副本作为注释参考。
2. **锚点导出形式**：编辑后导出的 YAML 会将锚点展开为内核等效的标准键值（与 Mihomo 官方语法文档的展开规则一致），确保直接可用且不因局部解除锁定而破坏引用。
3. **浏览器本地存储**：当前编辑状态自动保存在浏览器的 `localStorage`（key: `wb_mihomo_config_v1`），仅存在于本机浏览器；如在公共电脑使用，请结束前点击「清空示例 / 重置」。

---

## 参考资料

- 虚空终端 Docs（配置总览）：https://wiki.metacubex.one/config/
- Mihomo 官方完整配置示例：https://github.com/MetaCubeX/mihomo/blob/Meta/docs/config.yaml
- 参考内核版本：`mihomo v1.19.35`（2026-12-12）
