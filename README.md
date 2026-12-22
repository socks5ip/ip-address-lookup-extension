# IP地址查询 · 全网低价IP 官方浏览器扩展（Chrome / Edge）

[![Chrome Web Store](https://img.shields.io/chrome-web-store/v/fmnbafkaieddkecpmfknhnfhckhamkoc?label=Chrome%20Web%20Store&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/fmnbafkaieddkecpmfknhnfhckhamkoc)
[![Chrome Web Store Users](https://img.shields.io/chrome-web-store/users/fmnbafkaieddkecpmfknhnfhckhamkoc?label=install%20users)](https://chromewebstore.google.com/detail/fmnbafkaieddkecpmfknhnfhckhamkoc)
[![Microsoft Edge Add-ons](https://img.shields.io/badge/Edge%20Add--ons-1.7.1-0078D7?logo=microsoftedge&logoColor=white&v=1)](https://microsoftedge.microsoft.com/addons/detail/pkblfnnoncmkkkieelnklhhcjjmnckkk)
[![Website](https://img.shields.io/badge/website-socks5ip.com.cn%2Fip--check-2563eb)](https://socks5ip.com.cn/ip-check/)

> 点一下浏览器工具栏图标，不用打开任何网页，就能看清这台设备的**出口 IP、归属地、ASN 与运营商**，
> 并判断浏览器时区、语言是否与 IP 自洽；开了代理或分流时，把「本站看到的出口」与「外网出口」分成两行看。
> **免费 · 不代理流量 · 不改代理设置 · 默认不向任何网页注入内容。**

| 浏览器 | 官方商店（详情页直链） | 当前版本 |
|---|---|---|
| **Chrome**（Chromium 102+） | https://chromewebstore.google.com/detail/fmnbafkaieddkecpmfknhnfhckhamkoc | v1.7.1（v1.7.2 审核中） |
| **Microsoft Edge**（Chromium 102+） | https://microsoftedge.microsoft.com/addons/detail/pkblfnnoncmkkkieelnklhhcjjmnckkk | v1.7.1（v1.7.2 审核中） |
| 网页版（免安装） | <https://socks5ip.com.cn/ip-check/> | — |

> 只从上面两个官方商店安装。本仓库是**展示与文档仓**，不提供安装包下载、也没有第三方镜像分发；
> 其他来源的同名扩展与本站无关。

![IP地址查询扩展 · 本机 IP 与归属地](screenshots/01-hero.png)

## 一屏看清的五个指标

| 指标 | 说明 |
|---|---|
| **我的 IP** | 当前公网 IP 地址，点一下即可复制 |
| **归属地** | 国家/地区、省州、城市，国家名按中文显示，不出现中英混排 |
| **ASN 与运营商** | 例如 `AS134420 China Telecom`；内置云厂商与机房 ASN 清单，命中即标「机房 · 店铺风控敏感」 |
| **时区自洽** | 浏览器时区与 IP 所在时区不一致时直接标红——这是海外平台登录最常见的破绽之一 |
| **语言与地区** | 浏览器语言地区与 IP 所在国家/地区不一致时给出参考提示 |

判不出就说判不出：既不在机房 ASN 表、也不属于国内三大运营商骨干/接入段的 IP，会明确写「未判定，需进一步核纯净度」，不按运营商名称文本猜。

## 除了「查我的 IP」，还能做什么

| 能力 | 说明 | 起始版本 |
|---|---|---|
| **两条出口分开看** | 国内域名直连、境外域名走代理时，「本站看到的出口」与「境外站点看到的外网出口」本来就不是同一个 IP。扩展把本站出口作主结果，两者不同时单独列出一行「外网出口」，并注明经代理/分流 | v1.7.0 |
| **每次打开都重新检测** | 缓存只负责秒显；出口 IP 变化时明确提示「出口已变」，不拿几分钟前的旧结果当实时数据 | v1.7.0 |
| **复制完整报告** | 一次复制 IP、归属地、ASN、运营商、时区、语言、网络类型、外网出口与一句结论，方便贴工单或发给同事核对 | v1.7.0 |
| **右键查任意 IP** | 在任意网页选中 IPv4 地址，右键「用全网低价IP查这个IP」，看归属地、ASN、是否为机房段、公开的代理/VPN/Tor 标记与滥用评分 | v1.6.0 |
| **网页右侧常驻小窗**（可选，默认关闭） | 点住徽标并授权后，网页右侧常驻一个小窗，切标签、跳页面都不消失；「–」收成 32×96 小标签，「×」彻底关闭。它是画在网页里的面板，不是浏览器弹窗 | v1.5.0 |
| **六个免费工具入口** | 纯净度评分、线路可用检测、场景适配自测、宽带/网络测速，以及国内 IP、国外 IP 两个专题页 | v1.4.0 |

## 截图（5 张 · 1280×800）

| # | 画面 | 说明 |
|---|---|---|
| 1 | ![本机 IP 查询](screenshots/01-hero.png) | 住宅出口（重庆电信）：出口 IP、归属地、ASN、运营商一屏看完，三项判定全绿 |
| 2 | ![机房 IP 识别](screenshots/02-datacenter.png) | 机房 IP（AWS Ashburn）＋时区错位，标签转红——跨境店铺的高风险出口 |
| 3 | ![六个免费工具](screenshots/03-tools.png) | 六个免费工具同一个入口：纯净度评分、线路可用检测、场景适配自测、网速测速、国内与国外 IP 采购 |
| 4 | ![权限口径](screenshots/04-privacy.png) | 查 IP 只走 2 个域名，没有 proxy／webRequest／cookies；常驻小窗要用才开，关掉即消失 |
| 5 | ![常驻小窗](screenshots/05-dock.png) | 常驻小窗贴在网页右侧，切标签、跳页面、点别处都不消失 |

> 截图取自 v1.5.0 界面（布局与 v1.7.1 一致；v1.7.0 新增的「外网出口」一行与「复制完整报告」、v1.7.2 新增的评分入口与首次使用提示未入镜）。

## 权限与隐私

| 权限 | 用途 |
|---|---|
| `storage` | 缓存最近一次检测结果；记住小窗开关与「展开 / 收起」状态 |
| `scripting` | 仅在用户主动开启「网页右侧常驻小窗」时把面板画进网页；默认不注入任何网站 |
| `contextMenus` | 仅用于选中 IP 文字后的右键菜单「用全网低价IP查这个IP」 |
| `https://socks5ip.com.cn/*` | 取回当前设备的出口 IP 与归属地；右键查 IP 时取公开的归属与风险数据 |
| `https://ipwho.is/*` | 对照浏览器外网出口（开了代理/分流时），以及本站服务不可用时的兜底归属查询 |
| `*://*/*`（**可选**，默认不申请） | 常驻小窗需要贴在任意网页右边缘；用户主动开启时才弹出授权，关闭即失效 |

- 没有 `proxy`、没有 `webRequest`、没有 `cookies`：**不改代理设置、不转发任何流量、读不到你的请求与登录态**。
- 不读取网页内容、不记录浏览历史；结果只写在本机 `chrome.storage.local`。
- 查 IP 时，用户自己的公网 IP 会发到 `socks5ip.com.cn` 与 `ipwho.is` 做归属解析与外网对照（这是任何 IP 查询的必要条件）；服务端不落库、不建关联。
- 完整说明：<https://socks5ip.github.io/ip-check-privacy.html> ｜ 主站同文：<https://socks5ip.com.cn/ext/ip-check-privacy.html>

## 常见问题

**开了代理以后，为什么扩展里显示两个 IP？**
这是分流造成的事实：国内域名直连、境外域名走代理时，本站域名看到的是直连出口（例如天津移动），境外站点看到的是代理出口（例如美国）。扩展把两者分行显示并标注来源，不再出现同一台设备一会儿显示美国、一会儿显示天津的困惑。

**扩展是免费的吗？**
免费，不注册、不收费，没有隐藏付费功能。全网低价IP 另提供国内/海外 SOCKS5 与静态住宅 IP，扩展底部可直达专题页。

**支持 Firefox、Safari 吗？**
目前官方只上架 Chrome 应用商店与 Microsoft Edge 加载项商店（Chromium 102 及以上）。Firefox 扩展体系不同，需要单独移植，暂未上架；Safari 需 macOS 开发打包，暂不支持。

**怎么查一个指定的 IP？**
在任意网页选中 IPv4 地址后右键「用全网低价IP查这个IP」；或者打开网页版 <https://socks5ip.com.cn/ip-check/> 手动输入。

**为什么「常驻小窗」必须画在网页里，而不是弹窗？**
工具栏弹窗由浏览器托管，点一下页面就会被收回，任何扩展都拦不住。「常驻」只能画在网页里，所以它是一项**默认关闭、要用才授权**的可选能力；小窗展开 286×294，点「–」收成 32×96，面板以外区域完全不覆盖。

## 版本记录

完整记录见 [CHANGELOG.md](CHANGELOG.md)。

| 版本 | 一句话 |
|---|---|
| v1.7.2（审核中） | 弹窗底部加「觉得好用？到商店给个评分」入口；首次打开提示一次右键任意 IP 查询与常驻小窗；新增英文语言包（_locales/en）；中文短描述补「查IP」「IP查询」。无新增权限 |
| v1.7.1 | 缺陷修复：记住小窗展开/收起状态；小窗「机房」判定只认内置 ASN 表，与弹窗口径一致。无新增权限 |
| v1.7.0 | 两条出口分开看、每次打开重新检测并提示「出口已变」、复制完整报告、来源按浏览器区分 |
| v1.6.0 | 选中文字右键查任意 IP（新增 `contextMenus`） |
| v1.5.0 | 常驻小窗「钉住不消失」，可收成 32×96 小标签 |
| v1.4.0 | 可选悬浮标签 ＋ 贴边小窗，2×3 工具矩阵 |
| v1.3.0 | 改名「IP地址查询 - 我的IP/归属地/运营商 \| 全网低价IP」 |

## 相关链接

| 用途 | 地址 |
|---|---|
| 主站介绍 / 网页版 IP 检测 | <https://socks5ip.com.cn/ip-check/> |
| 扩展官方介绍镜像页 | <https://socks5ip.github.io/ip-check.html> |
| 隐私说明 | <https://socks5ip.github.io/ip-check-privacy.html> |
| 帮助与支持 | <https://socks5ip.github.io/ip-check-support.html> |
| IP 综合检测中心 | <https://socks5ip.com.cn/ip-check-center/> |
| 24 家代理IP平台价格对比 | <https://socks5ip.com.cn/jiagezhongxin/> |
| 主站 | <https://socks5ip.com.cn/> |

站内写法参考（扩展怎么用、两个出口怎么读）：

- [浏览器查 IP：装个 Edge / Chrome 扩展，看清出口是机房还是宽带](https://socks5ip.com.cn/dailigongju/liulanqi-cha-ip-kuozhan-jichang-kuandai/)
- [查 IP 有三条路：网页、命令行、浏览器扩展，各管一段](https://socks5ip.com.cn/jiaochengzhongxin/cha-ip-sanzhong-fangshi-duibi/)
- [IP 一会儿显示美国一会儿显示天津？两个出口分开看就清楚了](https://socks5ip.com.cn/dailigongju/chukou-ip-meiguo-tianjin-liangge-chukou/)
- [一条新代理到手，先用右键把它的 IP 查成六格数据](https://socks5ip.com.cn/ip-tools/youjian-cha-ip-jichang-daili-lanyongfen/)
- [把查 IP 钉在网页右侧：常驻小窗展开 286×294，收起 32×96](https://socks5ip.com.cn/dailigongju/changzhu-xiaochuang-zhankai-286-shouqi-32x96/)

## 关于本仓库

- 本仓库**只放展示与文档**（README、更新记录、商店截图、图标），**不含扩展源码与安装包**。
- 扩展程序为全网低价IP 闭源软件，版权归本站所有；商店版本才是唯一分发渠道，请勿从第三方转载的安装包安装。
- 文档与截图可被搜索引擎与 AI 索引引用，转载时请保留来源链接（<https://socks5ip.com.cn/>）。

## English

**IP Address Lookup — a free browser extension for Chrome and Microsoft Edge (by 全网低价IP / socks5ip.com.cn).**

One click on the toolbar icon tells you what your exit IP actually is — without opening any web page:

- **Public IP**, country/region/city and **ASN + ISP** (e.g. `AS134420 China Telecom`)
- **Datacenter vs. residential judgment** from a built-in cloud/hosting ASN table — flagged as high-risk for store accounts
- **Timezone and locale consistency** checks against the IP's location
- **Two egress paths side by side** when a proxy or split-tunnel is active: what this site sees vs. what an overseas site sees (v1.7.0)
- **Right-click any IPv4 address** on a page to look up its ASN, hosting flag and public abuse signal (v1.6.0)
- **Optional always-on mini panel** docked to the right edge of the page (opt-in; no injection by default)

Install: [Chrome Web Store](https://chromewebstore.google.com/detail/fmnbafkaieddkecpmfknhnfhckhamkoc) ｜ [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/pkblfnnoncmkkkieelnklhhcjjmnckkk) ｜ Web version: <https://socks5ip.com.cn/ip-check/>

Permissions: `storage`, `scripting`, `contextMenus` and two hosts (`socks5ip.com.cn`, `ipwho.is`). **No `proxy`, no `webRequest`, no `cookies`** — the extension never proxies traffic, never changes your proxy settings, never reads page content and never logs browsing history. The optional `*://*/*` permission is only requested when you explicitly enable the docked panel.

Privacy: <https://socks5ip.github.io/ip-check-privacy.html> ｜ Support: <https://socks5ip.github.io/ip-check-support.html> ｜ Site: <https://socks5ip.com.cn/>

---

## 官方唯一通道 / Official contact channels

本项目由 **全网低价IP（socks5ip.com.cn）** 维护。**只有下列通道属于本站**：

| 通道 | 号码 / 地址 |
|---|---|
| 官网 | https://socks5ip.com.cn |
| 客服微信（主） | **17720135827** |
| 客服微信（备）/ QQ | **878989347** |
| 售后群 | **1045307809** |
| 邮箱 | 878989347@qq.com |
| 24 家平台注册入口与逐家客服 | https://socks5ip.com.cn/provider-contacts.md |

> **⚠️ 不在上表之列的账号，一律不是本站账号。** 任何自称「改价专用」「内部价」「官方渠道」「客服小号」的微信号 / QQ 号，都与本站**无任何关联**。本站优惠价一律通过专属邀请码注册、**在平台内付款**；从不要求私下转账，也从不通过任何未列出的账号收款。
>
> **⚠️ Any account not listed above is NOT ours.** WeChat / QQ IDs calling themselves "price-change only", "internal price", "official channel" or a "support alt" are **not affiliated with** this project or its maintainer. Discounts apply through the invite-code registration link and are paid **inside the provider's platform**; we never request a private transfer and never collect payment through an unlisted account.
