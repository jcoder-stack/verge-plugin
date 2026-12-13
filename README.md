# verge-plugin

> **一句话：** 在网页上点几下，就把 Clash 订阅覆写成「让 AI / 指定流量从 **ISP 静态住宅 IP** 出口」的配置，输出可直接导入 **Clash Verge** 与 **ClashMi** 的 **YAML** 或 **JS 覆写脚本**。

写 Clash 的 `dialer-proxy`、`listeners`、AI 分流规则、DNS 防泄漏配置很繁琐，手改一次要半小时还容易出错。这个工具把这些**固化成可视化表单**——勾节点、填住宅 IP、选出口，剩下的 YAML 由它生成。

---

## 这个工具是用来干嘛的

**核心目的：方便、快捷地覆写「ISP 静态 IP 出口」。**

- 🏠 **把流量钉死到 ISP 静态住宅 IP 出口** —— 给 AI（**OpenAI / Claude / Google AI** 三大平台）、指纹浏览器或指定端口，绑定一个干净的家庭宽带住宅 IP，避免机房 IP 被风控、频繁验证、封号。
- 🔁 **住宅 IP 不能直连？自动加跳板** —— 住宅节点自动挂 `dialer-proxy` 借道你选的「高速中转」分组出站，无需手写链式代理。
- 📜 **输出「扩展脚本」形式（推荐）** —— 生成的不是死配置，而是一段 `main(params)` JS 覆写脚本，**挂在原订阅上，订阅更新后自动重新生效**，无需每次重做。同一份脚本 **Clash Verge 与 ClashMi 通用**；也支持完整 YAML 与 ClashMi 兼容 YAML。
- 🛡️ **顺手把 DNS 与 WebRTC 也堵上** —— 一键开启 fake-ip + 全加密 DoH + respect-rules 防 DNS 泄漏；STUN 常用端口统一走 AI 出口，防 WebRTC 暴露真实 IP。

> 简言之：**你负责勾节点、填住宅 IP；它负责把覆写脚本写好。**

---

## 适用场景

| 场景 | 怎么用 |
| --- | --- |
| **AI 服务走静态住宅 IP** | 把 ChatGPT、Claude、Gemini / AI Studio 等 AI 域名出口指向住宅节点，IP 干净、信任分高、不易触发验证。 |
| **指纹浏览器独立出口** | 给 AdsPower 的本地端口（如 `socks://127.0.0.1:1080`）绑定专用住宅节点，做到**账号级流量隔离**。 |
| **住宅 IP 直连差 / 连不上** | 住宅节点借道「高速中转」分组出站，延迟更稳，无需手动配链式代理。 |
| **防 DNS / WebRTC 泄漏** | 开启 DNS 防泄漏（可选 TUN 全局劫持），AI 出口 IP 与 DNS 出口一致。 |

---

## 快速开始

需要 **Node 18+**（用到内置 `fetch`）。生成逻辑与网页在子模块 `core/`（[verge-core](https://github.com/jcoder-stack/verge-core)）里，克隆时需一并拉取：

```bash
git clone --recursive https://github.com/jcoder-stack/verge-plugin.git
cd verge-plugin
npm install          # postinstall 会顺带安装 core 的依赖
npm start
# 浏览器打开 http://127.0.0.1:7788
```

已克隆过的仓库更新代码：

```bash
git pull && git submodule update --init
```

> 开发模式：`npm run dev`（文件变更自动重启）；运行测试：`npm test`（同时跑插件与 core 的测试）。
> 服务只监听 `127.0.0.1:7788`，端口可用环境变量 `PORT` 修改。

---

## 项目结构

```text
verge-plugin/
├── src/                        本地服务（Express 外壳）
│   ├── server.js               服务入口：托管 core/web 与 web-overlay、挂载路由
│   ├── routes/
│   │   └── api.js              三个接口：/api/fetch、/api/parse、/api/generate
│   └── web-overlay/
│       └── transport.js        网页 ↔ 本地服务的通信适配
├── core/                       子模块 verge-core：生成逻辑 + 网页（与浏览器扩展共用）
│   ├── lib/                    纯逻辑模块（与 HTTP 无关，易测试）
│   │   ├── subscription.js     订阅 Base64 解码 + 节点/分组摘要
│   │   ├── generate-yaml.js    生成完整 YAML / ClashMi 覆写
│   │   ├── generate-script.js  生成 JS 覆写脚本（main(params) 形式）
│   │   ├── dns.js              DNS 防泄漏段（两条生成路径共用）
│   │   ├── stun.js             UDP / WebRTC（STUN）防泄漏规则
│   │   └── ai-target.js        AI 出口目标回退链
│   ├── web/                    浏览器前端（被 server.js 静态托管）
│   │   ├── index.html          页面结构 + 默认 AI 规则列表
│   │   ├── app.js              前端交互逻辑
│   │   ├── ai-platforms.js     三大 AI 平台规则保底
│   │   └── node-filter.js      节点列表过滤
│   └── test/                   core 单元测试
├── test/                       插件接口测试（node:test）
├── docs/                       文档与截图
└── package.json
```

- **`core/web/` 就是"网页本身"**——浏览器直接访问的页面，不是后端代码。
- **`core/lib/` 是核心生成逻辑**——与 Express 解耦，路由层只负责收参、校验、分发。

---

## 界面操作说明

打开 `http://127.0.0.1:7788`，页面是三栏布局：**左栏配置**（步骤 1～3）、**中栏生成**（步骤 4）、**右栏预览**（步骤 5）。

> **最短路径**：① 输入订阅 → ② 勾中转节点 + 填住宅 IP → ③ 选 AI 出口 → ④ 生成 → 复制 / 下载导入。
> 顶部右上角「未加载 / 已加载 N 节点」是订阅加载状态指示。

![整体界面：左栏配置、中栏生成、右栏预览](docs/images/ui-full.png)

### ① 输入订阅

三种方式任选其一：

- **订阅 URL**：填地址点「拉取」——由本地后端代理请求，自动绕过浏览器 CORS，并把 `User-Agent` 伪装成 clash。
- **上传 YAML**：选本地 `.yml / .yaml / .txt` 文件，选中即解析。
- **粘贴 YAML**：粘贴文本点「解析」。

解析成功后状态栏显示「N 节点 / M 分组」，并填充第 ② 步的节点列表。（支持 Base64 编码订阅，后端自动解码。）

### ② 高速中转分组 + 住宅静态 IP ⭐

这是「ISP 静态 IP 出口」的核心。先组一个中转池，再录入住宅 IP，住宅会自动挂 `dialer-proxy` 借道中转池出站。

**第一步，配高速中转分组：**

- **分组名**：默认 `高速中转`，住宅节点会自动 `dialer-proxy` 指向它。
- **分组类型**：`select`（手动切）/ `url-test`（自动测速）。
- **勾选中转候选节点**：工具栏支持「全选 / 清空 / 仅选 [专线] / 关键字过滤」。

**第二步，录入住宅静态 IP（每行一条）** —— 填入你的 ISP 静态住宅 IP：

| 字段 | 说明 |
| --- | --- |
| **格式** | `hostname:port:username:password` 或 `username:password:hostname:port` |
| **类型** | `socks5` / `http` |
| **名称前缀** | 默认 `住宅`，决定自动生成的节点名 |
| **分组名** | 默认 `住宅节点`，这些住宅会归入此 select 分组，方便切换 |

命名规则：

- **单行** → 节点名 = 前缀本身（如 `住宅`）
- **多行** → 节点名 = `前缀-序号`（如 `住宅-1`、`住宅-2`）
- **显式命名** → 行首加 `name|`，如 `美国住宅A|us.example.com:30000:user:pass`
- `#` 开头是注释，UDP 默认开启
- 折叠面板「高级：直接用 JSON 数组」可粘贴完整节点对象，优先级更高

### ②.5 直连住宅订阅（无需中转）

如果住宅本身**可以直连**、不需要跳板，用这里。它是**独立于主订阅**的第二份订阅，勾选的完整节点会原样注入、不挂中转。

![直连住宅订阅与 AI 出口规则入口](docs/images/ui-residential.png)

- 子标签：**订阅 URL** / **粘贴 YAML**；分组名默认 `直连住宅`。
- ⚠️ **必须勾选**节点，被勾的代理才会注入，并出现在第 ③ 步「出口目标」下拉里。

### ③ AI 出口规则（OpenAI / Claude / Google AI）⭐

决定哪些流量走住宅出口、从哪个住宅出。

![出口目标、AI 总出口开关组与内置 Claude 规则列表](docs/images/ui-ai-rules.png)

- **出口目标**：从下拉按标签选——
  - `[直连组] 直连住宅` / `[直连] 具体节点` → 直接从住宅出，不经中转
  - `[住宅组] 住宅节点` → 在组内切换具体住宅来换出口 IP
  - 填**具体节点名** → 把出口钉死到该节点
- **AI 总出口开关组**（可选）：把「直连住宅 + 中转住宅」打包成一个开关组（默认名 `AI 总出口`），客户端里一键切「直连 ↔ 中转」。
- **AI 规则列表**：出厂预填约 120 条，按段落组织：

  | 段落 | 内容 |
  | --- | --- |
  | 自检 | `cloudflare.com/cdn-cgi/trace`、dnsleaktest、ipleak 等，与 AI 同链路，用来核对出口 IP 与 DNS |
  | OpenAI / ChatGPT / Codex | 主域名、`GEOSITE,openai`、CDN / Azure、Arkose 人机验证、LiveKit 语音、监控 |
  | Claude / Anthropic | 主域名、`GEOSITE,anthropic`、CDN、认证、遥测、IP 段 / ASN 兜底 |
  | Google AI / Gemini | Gemini、`GEOSITE,google-deepmind`、AI Studio / Gemini API、Vertex AI、Code Assist、Antigravity / Jules、NotebookLM / Labs、Workspace 内的 Gemini |
  | Gemini 页面依赖 | `accounts.google.com`、`www.google.com`、GA / GTM 等 9 条，与主站同出口避免同账号跨地区。**代价**：Google 搜索、全部 Google 登录与各网站的 GA / GTM 也会走住宅，不需要可删本段 |

  默认不整体放行 `google.com` / `googleapis.com`；需要的话勾选下面的「Google 全部服务」。
  支持 `DOMAIN` / `DOMAIN-SUFFIX` / `DOMAIN-KEYWORD` / `GEOSITE` / `IP-CIDR` / `IP-CIDR6` / `IP-ASN` 等前缀，**裸域名**默认按 `DOMAIN-SUFFIX` 处理，末尾修饰符（如 `no-resolve`）保留。
- **三大平台保底**：生成前会以预填列表为准，自动补回 OpenAI / Claude / Google AI 段落里缺失的规则，并在生成状态中提示「已自动补回 …」。自定义追加的规则保留不动。（浏览器刷新曾恢复过被删减的旧内容，导致脚本里只剩 OpenAI 一部分。）
- **AI 规则集（rule-providers）**：每行一个 URL 或 `name|url|behavior|interval`，生成 `rule-providers` 并前置 `RULE-SET` 规则。
- **Google 全部服务也走 AI 出口**（默认不勾）：让同一个 Google 账号只露出住宅 IP。规则排在 AI 规则之后、订阅规则之前：

  | 去向 | 域名 |
  | --- | --- |
  | AI 出口 | `google.com`、`*.google`、`google.com.hk`、`google.dev`、`googleapis.com`、`gstatic.com`、`googleusercontent.com`、`gmail.com`、`withgoogle.com`、`recaptcha.net` 等 |
  | 按订阅原规则（大流量） | YouTube 全套（`youtube.com`、`googlevideo.com`、`ytimg.com`，以及 `youtubei.googleapis.com`）、Chrome / Android 下载（`dl.google.com`、`gvt1.com`）、Drive 文件下载 |
  | 继续拦截 | 订阅里指向 REJECT 的 Google 广告规则原样保留 |

  订阅里 Google 域名的**直连**规则不保留，避免向 Google 暴露本地 IP。代价是住宅流量增加，住宅断线时 Google 服务也受影响。需要有 AI 规则才生效。

**DNS 防泄漏**（默认开启，推荐）及其子选项见下图与 [DNS 防泄漏](#dns-防泄漏) 一节：

![AI 规则集、DNS 防泄漏与两个高级折叠面板](docs/images/ui-dns-ext.png)

- └ **作为 LAN DNS 服务器开放**：默认只听 `127.0.0.1:1053`；勾选后听 `0.0.0.0:1053`，供同网段设备 / 软路由使用。
- └ **同时启用 TUN 模式 + DNS 劫持**：写入 `tun.enable + dns-hijack`。**Clash Verge 会用自己「TUN 设置」覆盖整个 tun 块**，在 Verge 里仍需到界面打开 TUN；本项只对 ClashMi、裸 mihomo 等自行管理 TUN 的宿主直接生效。
- └ **普通境外域名的 DNS 也经 AI 总出口发出**（默认不勾）：勾选后 DNS 泄漏检测固定显示住宅所在地；代价是解析变慢，住宅断线时普通境外网站的解析也受影响。详见 [DNS 防泄漏](#dns-防泄漏)。
- **UDP / WebRTC 防泄漏**（默认勾选）：见 [WebRTC / STUN 防泄漏](#webrtc--stun-防泄漏)。

### 高级：端口映射 与 扩展 Hook 📜

![特定端口代理入口与自定义扩展 Hook（main(params) 形式）](docs/images/ui-advanced.png)

- **特定端口代理入口**：点「+ 添加端口映射」，为本地端口绑定出口。
  例：AdsPower 连 `socks://127.0.0.1:1080`，目标填**住宅节点名**或 `AI 总出口`（最终出口，**不要填中转分组**）。生成 `listeners` + `IN-PORT` 规则。
  端口入口**只监听 `127.0.0.1`**（`listen` 字段），不会暴露给局域网。
- **用户自定义扩展 Hook**：追加一段 `main(params)` 形式的 JS 变换。YAML 输出时在服务端 vm 沙箱执行；JS 输出时原样嵌入脚本末尾（IIFE 隔离）。适合在生成结果上再做个性化改写。

### ④ 生成（中栏）

- **输出格式**：
  - `JS 覆写脚本`（**推荐**）—— 只封装变换逻辑，挂在原订阅上，**订阅更新后自动重算**。
  - `完整 YAML` —— 合并源订阅的完整配置，导入后独立运行、不依赖原订阅。
- 按钮：**生成** / **下载**（`.yml` / `.js`）/ **复制** / **Export for ClashMi**（一键导出 mihomo 兼容 YAML 并下载，无需先点生成）。
- 底部显示选中节点统计（中转 + 直连）。

### ⑤ 输出预览（右栏）

展示生成的 YAML / 脚本全文，核对无误后复制或下载导入。

---

## 输出格式：为什么推荐「扩展脚本」

| | JS 覆写脚本（推荐） | 完整 YAML | ClashMi YAML |
| --- | --- | --- | --- |
| 内容 | 仅 `main(params)` 变换逻辑 | 合并源订阅的完整配置 | mihomo 兼容完整配置 |
| 依赖原订阅 | 是，挂在原订阅上 | 否，独立运行 | 否 |
| **订阅更新** | **自动重新生效** | 需重新生成 | 需重新生成 |
| 导入类型 | Clash Verge **Script 覆写** / ClashMi **核心覆写** | Profile / Merge 覆写 | ClashMi 配置 |
| 体积 | 小 | 大 | 大 |

> 「扩展脚本」最大的好处：**订阅的节点变了，你的覆写逻辑不用重做**——脚本会在每次订阅更新时自动套用。

---

## DNS 防泄漏

参考 [七尺鱼 DNS 防泄漏方案](https://github.com/qichiyuhub/rule/blob/main/config/mihomo/configdns.yaml)。启用后**整体替换**订阅里的 DNS 与 sniffer 配置（`fake-ip`，`fake-ip-range: 28.0.0.1/8`，`respect-rules: true`），按用途分层：

| 层 | 用途 | 上游 |
| --- | --- | --- |
| `nameserver-policy`（AI） | AI 规则里的域名 | `1.1.1.1` DoH，**经 AI 总出口发出**，解析结果与真实出口同区域 |
| `nameserver-policy`（国内） | `geosite:cn` | 阿里 / 腾讯 DoH（纯 IP 多入口） |
| `direct-nameserver` | 直连出站的域名 | 阿里 / 腾讯 DoH |
| `nameserver`（兜底） | 其余境外域名（含 DNS 检测站的随机域名） | `1.1.1.1` + `8.8.8.8` DoH，默认 `#RULES` 按规则选出口；勾选「普通境外域名的 DNS 也经 AI 总出口发出」后固定 `#AI 总出口` |
| `proxy-server-nameserver` | 机场节点域名 | **继承订阅自带的 DNS**（见下） |

- **国内 DoH 用纯 IP**（`223.5.5.5` / `223.6.6.6` / `1.12.12.12` / `120.53.53.53`）：不依赖 bootstrap 解析，任一入口可达即可。
- **节点域名继承订阅 DNS**：部分机场只有自家 DoH 能给出可用入口（分区解析），公共 DNS 解析出的 IP 握不上手。继承时会过滤：
  - `#出站` 后缀（节点解析只能直连）、`system` / `dhcp`、境外公共 DNS；
  - **本机回环地址**（`127.x` / `localhost` / `::1`）：有的订阅（如 MESL）把节点 DNS 指向自身的 `dns.listen`（`udp://127.0.0.1:7874`），而本配置会把 listen 改成 1053，原地址无人监听，会导致**全部节点失败**，因此回退到订阅的 `nameserver`。
  - 过滤后为空则用国内 DoH。
- **sniffer**：HTTP / TLS / QUIC 嗅探，配合 fake-ip 还原真实目标域名。
- **fake-ip-filter**：排除不兼容 fake-ip 的域名（局域网、校时、Windows 连通性检测等）。

> **DNS 检测显示的位置**：不勾选「经 AI 总出口」时，dnsleaktest 等检测站显示的是当前普通节点所在地（例如机场节点在阿联酋就显示阿联酋）。这不算泄漏——AI 域名始终经住宅解析——但如果希望检测结果与住宅一致，就勾上该选项。
>
> **Clash Verge 的「DNS 覆写」请保持关闭**，否则 Verge 会接管 `dns.*` 字段，本配置的 DNS 段不生效。

可选增强：**LAN DNS** 对外开放、**TUN 模式**全系统 DNS 劫持（见第 ③ 步）。

---

## WebRTC / STUN 防泄漏

网页可以通过 WebRTC 向 STUN 服务器发 UDP 请求拿到你的真实 IP。如果 STUN 命中了订阅里的直连规则（例如国内 STUN），真实 IP 就会暴露，这与 DNS 无关。

勾选「UDP / WebRTC 防泄漏」后，生成两条规则，排在端口入口（`IN-PORT`）之后、AI 规则之前：

```text
AND,((NETWORK,UDP),(DST-PORT,3478-3481/5349-5350/19302-19309)),AI 总出口
AND,((NETWORK,UDP),(DST-PORT,3478-3481/5349-5350/19302-19309)),REJECT
```

- 出口支持 UDP 时，STUN 从住宅出去，检测到的是住宅 IP；
- 出口不支持 UDP 时，mihomo 会跳过第一条，由第二条直接**拒绝**，不会回落到直连。
- 代价：使用这些端口的会议、语音软件会绕行住宅或无法连接；非常用端口的 STUN 不在覆盖范围；没有住宅出口时不生成。

---

## 导入 Clash Verge

1. 第 ④ 步生成后，点 **复制** 或 **下载**。
2. 打开 Clash Verge → 订阅 / Profiles。
3. 按输出格式新建覆写：
   - **JS 脚本** → 在原订阅上新建 **Script 类型**覆写，粘贴脚本内容（推荐）。
   - **YAML** → 新建本地 Profile，或作为 Merge 覆写。
4. 启用覆写并切换到生成的配置。

---

## 导入 ClashMi

[ClashMi](https://github.com/KaringX/clashmi)（iOS / macOS / Android / Windows）支持 JS 覆写：它把订阅解析成对象后调用 `main(config)`，再把返回值交给 mihomo 内核。生成的脚本入口是 `main(params)`，只用第一个参数，**同一份 `.js` 不用改就能用**。

**第一步：导入脚本**

1. 首页菜单 → **核心设置** → **覆写**，点右上角 **➕**。
2. 任选一种导入方式：**导入配置文件**（选下载的 `.js`）、**从剪贴板导入**（生成器里点「复制」后用）、添加配置链接、扫描二维码。
3. 文件扩展名必须是 `.js`，ClashMi 靠扩展名区分 JS 脚本和 YAML。

**第二步：给订阅启用**

1. **我的配置** → 打开对应订阅 → **编辑配置**。
2. 把 **核心覆写** 选成刚导入的脚本，保存后重新连接。

覆写库是全局的，但每个订阅单独选用，只对选了它的订阅生效。脚本里写的是该订阅的中转节点名，换机场一般要重新生成一份。

**与 Clash Verge 的差异**

- **内置覆写**：订阅选了自定义覆写后，ClashMi 默认不再叠加内置的 DNS / TUN 覆写（除非手动打开「附加内置覆写」），脚本写的 DNS 防泄漏原样生效。
- **TUN**：Verge 会用自己的 TUN 设置盖掉脚本的 `tun` 块，ClashMi 不会。生成时勾了「同时启用 TUN + DNS 劫持」，在 ClashMi 里会直接生效。手机上连接后出现 VPN 图标即流量经虚拟网卡，本身就是 TUN 方式。
- **第二个参数**：Verge 调用 `main(config, profileName)`，ClashMi 只传 `config`。自定义扩展 Hook 里如果用到订阅名，在 ClashMi 里是 `undefined`；默认输出不受影响。
- **AI 端口 1080**：`IN-PORT,1080` 对应的本地监听端口在手机上只有手动把 App 代理指过去才有用；走 TUN 的流量照样按 AI 规则分流。
- **iOS 内存上限**：VPN 进程有约 50M 内存限制，规则太多会被系统杀掉，表现为连上就断。
- **日志**：排查住宅链路时，把日志级别从 `error` 调到 `info`，才能看到 `dial 住宅 …` 这类拨号错误。

> 如果不想用脚本，也可以点生成器的 **Export for ClashMi** 导出完整 YAML 直接作为配置导入；缺点是订阅节点变了需要重新导出。
>
> 脚本里含住宅账号密码，请用本地文件或剪贴板导入，**不要放到公开 URL 再用「添加配置链接」**。

---

## 核心概念

- **dialer-proxy 跳板链**：住宅节点不直接出站，先连「高速中转」组里某节点，再从住宅 IP 落地。中转组是「跳板」，住宅是「最终出口」。
- **中转住宅 vs 直连住宅**：前者借道中转组（住宅直连差时用），后者原样注入直接出站（住宅可直连时用）。
- **出口目标填谁**：想在多个住宅间切换 → 填**分组名**（`住宅节点` / `直连住宅` / `AI 总出口`）；想钉死出口 → 填**具体节点名**。**端口映射目标**应填住宅节点名，**不要填中转分组**。

---

## 常见问题

**导入脚本后机场节点全部失败**
多半是订阅的 DNS 写法特殊。先用最新代码重新生成（已兼容节点 DNS 指向本机 `dns.listen` 的订阅），再确认 Clash Verge 的「DNS 覆写」是关闭的。

**Clash Verge 提示「扩展配置或脚本写入了由应用设置接管的字段」**
Verge 会接管 `ipv6`、开启 DNS 覆写时的 `dns.*` 等字段，这些字段的值以 Verge 设置为准，提示本身不影响分流。

**住宅接不上，中转节点本身正常**
很多机场的节点**只放行 10000 以下的目标端口**，而住宅代理常用 12321 / 12324 这类高位端口，请求在机场这一段就被断开（日志里是 `EOF` 或 `ws closed`）。判断方法：经该节点访问 `http://portquiz.net:9999/` 能通、`http://portquiz.net:10000/` 不通。解决：向住宅商要 10000 以下的端口，或换不限端口的中转。

**脚本里 AI 规则比预期少**
用最新代码重新生成即可，三大平台的规则会自动补回；生成状态栏会提示补回了多少条。

**ClashMi 上 claude.ai 报 `Connection terminated during handshake`**
DNS 没问题时，这通常是「高速中转 → 住宅」这一跳没接通。先在手机上换一个中转节点重试；再排查是否有其他设备同时大量使用同一个住宅（可先退出另一台设备的客户端对比），以及住宅本身是否不稳定。把 ClashMi 日志级别调到 `info` 可以看到具体拨号错误。

**怎么确认生效**
打开 `https://www.cloudflare.com/cdn-cgi/trace`，`ip=` 应为住宅 IP；勾选「经 AI 总出口」后在 dnsleaktest.com 做 Extended test，应显示住宅所在地。

---

## 安全提示

- 扩展脚本在**服务端 Node `vm` 沙箱**执行（3 秒超时），可访问 `params`。**仅本地 `127.0.0.1` 使用，切勿暴露到公网。**
- 订阅 URL 后端代理只转发 GET，`User-Agent` 伪装成 clash。
- 住宅 IP 账号密码会出现在生成结果 / 预览里，分享前请脱敏；生成的脚本不要提交到 git。
- 不要把共享出口 IP（机场节点出口）加进住宅代理的 IP 白名单，同出口的其他用户会无需密码使用你的住宅。

---

## 配置效果

导入生成的覆写后，Clash 客户端里会自动出现这几个分组：**美国高速中转**（中转池）、**住宅节点**（挂 `dialer-proxy` 的住宅出口）、**AI 总出口**（指向住宅节点的开关组）。

![客户端代理分组：美国高速中转、住宅节点（ProxyStore1/2）、AI 总出口](docs/images/result-2.png)

在「连接」里能看到分流真实生效——`api.anthropic.com:443`（Claude 流量）走 **AI 总出口 → 住宅节点 → ProxyStore2** 的住宅出口链路，而普通流量走 **美国高速中转 → 美国 01**，两条路径互不干扰：

![连接路由：api.anthropic.com 走 AI 总出口/住宅节点/ProxyStore2，其它走美国高速中转](docs/images/result-1.png)

## 验证结果

本地浏览器访问 <https://ip.net.coffee/claude>：AI 信任评分满分、出口为美国家庭住宅 IP、无 VPN/代理/Tor 特征、DNS 与 WebRTC 均无泄漏。

![验证结果：Claude AI 信任评分 100，出口为美国家庭住宅 IP，DNS / WebRTC 无泄漏](docs/image.png)
