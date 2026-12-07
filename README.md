# NetCheck · 个人网络分流检测台

零后端、零第三方统计的纯前端单文件网络分流检测页面，专为 **「静态住宅 IP（AI 专线）+ 国际中转（日常与 MATCH 兜底）+ 国内直连」** 的三段链式分流架构设计，电脑（Clash Verge Rev）与手机（Shadowrocket 等）均可直接使用。

## 核心功能

1. **三段分流与出口核验**
   - **静态住宅 IP 出口**：同时读取 `claude.ai` 与 `chatgpt.com` 的真实出口 IP，核验两者是否严格一致，并测试 Google / Gemini 连通性与延迟。
   - **日常上网 & MATCH 兜底出口**：验证常规海外代理出口与未收录海外站点（`ipinfo.io` / 备用 `v4.ident.me`）均走中转而非国内直连；附带 YouTube、维基百科延迟检测。
   - **国内直连出口**：读取本地宽带 IP（`myip.ipip.net`，备用 `speedtest.cn`），测试百度、哔哩哔哩、淘宝延迟。
2. **预期静态住宅 IP 锁定**
   - 支持手动填写或一键「锁定当前 AI 出口」，数据**仅保存在当前浏览器的 `localStorage`**，绝不写进源码，安全托管公网。
   - 出口发生漂移时顶部红标报警。
3. **住宅 IP 纯净度与浏览器环境**
   - 自动展示 ASN、ISP、归属地、IP 时区及第三方风险标记（`ipquery.io` / `ipwho.is` / `ipinfo.io` 逐级降级），并提供 Ping0 / Scamalytics / IPinfo 一键复核入口。
   - 自动对比浏览器时区与住宅 IP 时区差异。
   - 支持添加自定义站点探针（Ping 测速或 Cloudflare Trace 读 IP）。
4. **三大防泄露检测**
   - **DNS 泄露**：Fastly / Surfshark / ipleak / bash.ws 四路并行交叉验证。
   - **WebRTC 泄露**：Google / Cloudflare / Twilio / 小米国内 STUN，检测 TUN 是否完整兜住 UDP。
   - **IPv6 泄露**：`v6.ident.me` + `api6.ipify.org`，检查双栈是否暴露国内宽带 IPv6。
5. **脱敏打码 & 一键复制诊断报告**
   - 开启「隐藏 IP/地区」后自动遮罩 IP 后两段与城市，支持直接复制脱敏后的 Markdown 诊断报告。

## 本地预览

```powershell
python -m http.server 18765 --bind 127.0.0.1 --directory G:\Gemini\net-check
```

然后浏览器打开 `http://127.0.0.1:18765/`。

## 免费部署（电脑 + 手机共用同一 HTTPS 链接）

### 方式 1：Cloudflare Pages（推荐，免 Git 也能拖拽）
1. 登录 Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Upload assets**。
2. 输入项目名（如 `my-netcheck`），直接把 `G:\Gemini\net-check` 文件夹拖进去部署。
3. 部署完成后即可获得 `https://<项目名>.pages.dev`（也可绑定自己的自定义域名）。

### 方式 2：GitHub Pages
1. 在 GitHub 新建仓库并上传 `index.html`。
2. 打开仓库 **Settings → Pages → Source** 选择主分支根目录保存即可。
