# Cutting Trees on Cliff — Unity Playable Ad

一款基于 **Unity + Luna** 开发的广告试玩（Playable Ad）小游戏，用于 AppLovin、Moloco、Unity Ads、
Meta、Google、Snapchat 等渠道的投放素材交付。

在线试玩：**https://life911.github.io/cutting-trees-on-cliff/**（建议手机竖屏打开，体验最接近真实投放场景）

## 玩法

拖拽（Drag to Move）控制角色移动：

1. 靠近树木自动砍伐，获得原木
2. 把原木搬运、堆叠到指定区域，加工成木板
3. 木板送上传送带自动售卖，换取金币
4. 用金币扩建场地、解锁更多树木与工位，形成"采集 → 加工 → 出售 → 扩建"的循环

单局节奏控制在 30~60 秒内，从第一秒就给出可交互的目标，符合试玩广告"3 秒抓住用户、15 秒内产生转化意愿"的设计约束。

## 技术实现

| 项 | 说明 |
| --- | --- |
| 引擎 | Unity WebGL（项目内 `SuoYou` 工程导出的 playable 构建） |
| 投放 SDK | Luna Playable SDK，构建版本 `3.0.31`（页面 console 可见 `Build Info Version: 3.0.31 \| Channel: appLovin`） |
| 交付形态 | **单文件 HTML**，约 3.4MB，整包只有 1 个网络请求 |
| 资源加载 | 贴图 / 音频 / JSON / 脚本全部 base64 内联，运行时通过 `Blob + URL.createObjectURL` 动态注入执行，不依赖任何 CDN 或外部资源目录 |
| 渠道适配 | 用 `typeof mraid !== 'undefined'` 探测容器：在 MRAID 环境走 `mraid.open` 跳转，脱离广告容器时回退到普通商店跳转，因此可直接部署到静态站点独立运行 |
| 输入适配 | 触控拖拽 + 鼠标拖拽双适配，横竖屏自适应（竖屏为设计基准，750 x 1334） |
| 体积控制 | 单文件 < 5MB，满足主流渠道对 playable 包体的上限要求 |

工程侧配套一套打包工具，按渠道批量产出：`applovin / moloco / unity` 为单文件 HTML，
`facebook / google / snapchat` 为 `index.html + js/*.js` 分包形态，本次开源的是 appLovin 渠道产物。

## 目录结构

```
cutting-trees-on-cliff/
├── index.html   # 完整的 playable 构建（单文件，含全部内联资源）
└── README.md
```

## 本地运行

页面依赖 `Blob` 注入脚本，请通过 HTTP 打开，不要直接双击 HTML（`file://` 在部分浏览器会被安全策略拦截）：

```bash
# 在本目录执行
python -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 说明

- 本仓库内容为**广告投放用的 playable 构建产物**，不是完整游戏工程，不包含 Unity 源码与美术源文件。
- 页面内的跳转按钮指向示例 App Store / Google Play 页面，仅用于演示转化链路。

---

Unity WebGL playable ad built with the Luna Playable SDK — a single self-contained HTML file (all assets inlined, one network request) that also runs standalone outside an ad container.
