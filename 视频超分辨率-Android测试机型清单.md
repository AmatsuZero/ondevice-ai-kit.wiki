# Android 测试机型清单

更新：2026-12-03。范围：**Android 播放时的系统／厂商视频超分**。本页用于借机和确认库存；[研究结果与证据](Android系统与厂商视频超分)另页维护。

## 优先测试机型

**先找一台 Pixel 9a，再找任意一台名单内的三星、小米或 OPPO。能多借时，再加一台国行荣耀和一台老麒麟华为。** 同一品牌有多台时先回传库存，不用为了凑齐清单而升级系统、刷 ROM 或换区。

| 顺序 | 优先物色 | 同组备选 | 借来要验证什么 |
|---|---|---|---|
| 1 · Google 基准 | **Pixel 9a / Android 15（API 35）** | 其他系统版本的 Pixel 9a；Pixel 10 Pro / Android 16；Pixel 9 Pro XL / Android 14 或 16 | Pixel 9a/API 35 云真机曾产生 Google 增强画面，仍欠运动实拍的同帧对照。Pixel 9 Pro XL/API 36 在 Pcloudy 未创建可用会话并回退；本地机可判断结果是否复现，API 34 可作额外对照。Pixel 10 Pro 是名单候选，还没有本项目正例。 |
| 2 · 跨品牌 Google | **Galaxy S25+**，优先 `SM-S9360` 或 `SM-S936B`；亦可借 Xiaomi 15 `24129PN74G` | Galaxy S25 Ultra、S26+、S26 Ultra、S24（准确后缀看下表）；Xiaomi 14 `23127PN0CG`；OPPO Reno15 Pro / Mini `CPH2813`；vivo V60 `V2511` | 选一台能正常使用 Google Play 服务的现有零售机。Google 超分和厂商系统功能分开测。S26 基础款也可测 Google，不作为三星 ProScaler 正例。 |
| 3 · 荣耀 Video Kit | **国行 Magic6 Pro `BVL-AN16`**，MagicOS 7.2+ | 国行 Magic7 Pro `PTP-AN10`；其他符合系统／地区条件的荣耀，可先报机型 | 官方有第三方解码器接入说明；这两台是按 ROM 条件筛出的借机候选，尚未证实支持。用 288p HEVC 查超分、540p HEVC 查锐化，再复测 Demo 所用 AVC。 |
| 4 · 华为 HMS AV Pipeline | **Mate 40 Pro（麒麟 9000，`NOH-AN00`／`NOH-NX9` 优先核对）**，先报完整系统版本、确认可装 Android APK | Mate 40（麒麟 9000E）；P40 Pro（麒麟 990 5G，`ELS-NX9`）；P30 Pro（麒麟 980，`VOG-L29`，仅低帧率对照） | 优先覆盖官方样例写明的旧麒麟和系统条件。仅能安装 HarmonyOS 原生应用的机型请单列，它走另一套 API。 |

**给 QA 的回传格式**（有哪台先回哪台）：`品牌｜商品名｜关于手机里的完整型号｜系统版本和完整版本号｜国行/国际版（或 ROM 地区）｜Google Play 商店能否正常打开（仅 Google 路线）｜可借时间`。华为请再回传 SoC 和是否允许安装 Android APK。截图只保留上述字段，遮住序列号、IMEI 和账号。拿到手机后由研发核对 `adb shell getprop ro.product.model`，不按包装盒商品名判断。

## Google Media Enhancement：按品牌查型号

**下表表示客户端名单命中，不能当作实测支持清单。** 用 [Google 官方 Maven](https://dl.google.com/dl/android/maven2/com/google/android/gms/play-services-media-effect-enhancement/maven-metadata.xml) 的两版 AAR 核对：当前探针使用 `16.0.0-beta09`（142 个型号键）；本次官方仓库最新发布为 `16.0.0-beta10`（147 个）。按实际 `Build.MODEL` 转小写精确匹配 [Google Play 认证目录](https://support.google.com/googleplay/answer/1727131?hl=en) 的 [2026-12-02 快照](https://storage.googleapis.com/play_public/supported_devices.csv?generation=1796213219204440)。beta10 的 **130 个型号键**可映射到 **5 个零售品牌、132 条不同认证记录**；另外 17 个键没有商品名映射。beta09 的同口径为 **126/142**。下表按商品名合并重复 SKU；[下载逐型号 CSV（含 beta09／beta10 标志和对照机）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/61b634f80e8b0090a5e027bc3727c62e/google-enhancement-play-models-20261130.csv)。

遵照 [Google 接入指南](https://developer.android.com/media/ai-enhancement/get-started)，借到后还要检查 Play 服务、SDK 运行时判断、动态模块和实际增强输出。国行机器若恰好命中型号，也要单独确认 Play 服务；没命中不等于厂商自有功能不可用。

| 品牌 | 商品名（库存名称） | 精确型号 / Build.MODEL |
|---|---|---|
| Google | Pixel 9 系列 | `Pixel 9`, `Pixel 9 Pro`, `Pixel 9 Pro XL`, `Pixel 9 Pro Fold`, `Pixel 9a` |
| Google | Pixel 10 系列 | `Pixel 10`, `Pixel 10 Pro`, `Pixel 10 Pro XL`, `Pixel 10 Pro Fold`, `Pixel 10a` |
| Google | Pixel 6 系列 | `Pixel 6`, `Pixel 6 Pro`, `Pixel 6a` |
| Google | Pixel 7 系列 | `Pixel 7`, `Pixel 7 Pro`, `Pixel 7a` |
| Google | Pixel 8 系列 | `Pixel 8`, `Pixel 8 Pro`, `Pixel 8a` |
| Google | Pixel Fold | `Pixel Fold` |
| Google | Pixel 11 系列 | `Pixel 11` ★, `Pixel 11 Pro` ★, `Pixel 11 Pro XL` ★, `Pixel 11 Pro Fold` ★ |
| Samsung | Galaxy S22 | `SM-S9010`, `SM-S901B`, `SM-S901E`, `SM-S901N`, `SM-S901U`, `SM-S901U1`, `SM-S901W` |
| Samsung | Galaxy S22 Ultra | `SM-S9080`, `SM-S908B`, `SM-S908E`, `SM-S908N`, `SM-S908U`, `SM-S908U1`, `SM-S908W` |
| Samsung | Galaxy S22+ | `SM-S9060`, `SM-S906B`, `SM-S906E`, `SM-S906N`, `SM-S906U`, `SM-S906U1`, `SM-S906W` |
| Samsung | Galaxy S23 | `SM-S9110`, `SM-S911B`, `SM-S911N`, `SM-S911U`, `SM-S911U1`, `SM-S911W` |
| Samsung | Galaxy S23 Ultra | `SM-S9180`, `SM-S918B`, `SM-S918N`, `SM-S918Q`, `SM-S918U`, `SM-S918U1`, `SM-S918W` |
| Samsung | Galaxy S23+ | `SM-S9160`, `SM-S916B`, `SM-S916N`, `SM-S916U`, `SM-S916U1`, `SM-S916W` |
| Samsung | Galaxy S24 | `SM-S9210`, `SM-S921B`, `SM-S921N`, `SM-S921U`, `SM-S921U1`, `SM-S921W` |
| Samsung | Galaxy S24 Ultra | `SM-S9280`, `SM-S928B`, `SM-S928N`, `SM-S928U`, `SM-S928U1`, `SM-S928W` |
| Samsung | Galaxy S24+ | `SM-S9260`, `SM-S926B`, `SM-S926N`, `SM-S926U`, `SM-S926U1`, `SM-S926W` |
| Samsung | Galaxy S25 | `SM-S9310`, `SM-S931B`, `SM-S931N`, `SM-S931U`, `SM-S931U1`, `SM-S931W` |
| Samsung | Galaxy S25 Ultra | `SM-S9380`, `SM-S938B`, `SM-S938N`, `SM-S938U`, `SM-S938U1`, `SM-S938W` |
| Samsung | Galaxy S25+ | `SM-S9360`, `SM-S936B`, `SM-S936N`, `SM-S936U`, `SM-S936U1`, `SM-S936W` |
| Samsung | Galaxy S26 | `SM-S9420`, `SM-S942B`, `SM-S942N`, `SM-S942U`, `SM-S942U1`, `SM-S942W` |
| Samsung | Galaxy S26 Ultra | `SM-S9480`, `SM-S948B`, `SM-S948N`, `SM-S948U`, `SM-S948U1`, `SM-S948W` |
| Samsung | Galaxy S26+ | `SM-S9470`, `SM-S947B`, `SM-S947N`, `SM-S947U`, `SM-S947U1`, `SM-S947W` |
| Xiaomi | Xiaomi 14 | `23127PN0CG` |
| Xiaomi | Xiaomi 15 | `24129PN74G` |
| OPPO | Reno14 Pro 5G | `CPH2739` |
| OPPO | Reno15 Pro 5G | `CPH2813` |
| OPPO | Reno15 Pro Mini 5G | `CPH2813` |
| vivo | S60 | `V2571A` |
| vivo | V60 | `V2511` |
| vivo | V70 | `V2538` |
| vivo | X200 FE | `V2503` |
| vivo | X300 Pro | `V2502A`, `V2514` |
| vivo | X300 Pro 卫星通信版 | `V2502DA` |
| vivo | Y31 5G | `V2521` |

`★` 表示只在 beta10，当前 beta09 APK 不会把它当名单内机型。余下 **17 个未映射键**留在这里供 QA 按精确型号反查，勿据此推断商品名或库存：`pixel 11a` ★, `sm-s901d`, `sm-s901j`, `sm-s906d`, `sm-s906j`, `sm-s908d`, `sm-s908j`, `sm-s911q`, `sm-s916q`, `sm-s931e`, `sm-s936e`, `sm-s938e`, `sm-s942e`, `sm-s947e`, `sm-s948e`, `t970k`, `t970m`。

## 厂商自己的功能：按路线补借

| 品牌／路线 | 值得查库存的机型 | 已知范围与测什么 |
|---|---|---|
| **Samsung / 三星** | Galaxy **S25+、S25 Ultra、S26+、S26 Ultra**；型号见 Google 表 | [S25](https://www.samsung.com/uk/smartphones/galaxy-s25/) 和 [S26](https://www.samsung.com/us/smartphones/galaxy-s26-ultra/) 官方资料列出对应 Plus/Ultra 的 ProScaler 显示增强。基础款可测 Google，不能当 ProScaler 正例。尚无普通 APK 可读取或启停 ProScaler 的公开凭据。 |
| **Xiaomi / 小米** | Xiaomi **15** `24129PN74G`；Xiaomi **14** `23127PN0CG` 可优先做 Google 对照 | [Xiaomi 15](https://www.mi.com/uk/support/faq/details/KA-543962/)有系统 Upscale 说明，[工具箱](https://www.mi.com/uk/support/faq/details/KA-733477/)列 VLC。用同一低清本地片比较 VLC 与自研包，另测 Google；不外推 Xiaomi 14 或国行 ROM 的厂商开关。Xiaomi 14 `23127PN0CC` 不在两版 Google 表。 |
| **POCO** | **F8 Pro、X8 Pro、X8 Pro Max**，优先全球版 | 官方 [F8 Pro FAQ](https://www.mi.com/global/support/faq/details/KA-628083/)列影音超分；[X8 Pro 系列资料](https://www.mi.com/global/support/article/KA-694265/)给出播放工具箱入口。普通 APK 准入待测。F7/F8 Ultra 的 Dual-core Visuals 文档限指定应用／场景，不优先借。 |
| **Redmi / 红米** | **Redmi 13C** 只作工具箱对照；**REDMI 15** 不作为厂商超分正例 | [13C](https://www.mi.com/uk/support/faq/details/KA-503698/)资料只核到管理视频应用，[REDMI 15](https://www.mi.com/global/support/faq/details/KA-592870/)明确标为影音超分不支持。 |
| **OPPO** | **Find X3 Pro `CPH2173`**（新加坡版优先）；国行 Find X3 系列可另报 ROM | [新加坡资料](https://www.oppo.com/sg/smartphones/series-find-x/find-x3-pro/)只对具名应用说明清晰度增强，[国行资料](https://www.oppo.com/cn/smartphones/series-find-x/find-x3-series/)列不同的适配应用。先用系统相册做低清片开关对照，再查普通 APK。该 CPH2173 未命中 Google；Google 路线优先借 `CPH2813`（印度 Reno15 Pro Mini、越南 Reno15 Pro；印度 Reno15 Pro `CPH2811` 不命中）。 |
| **HONOR / 荣耀** | 国行 **Magic6 Pro `BVL-AN16`、Magic7 Pro `PTP-AN10`**仍是后续候选；**先确认 Video Kit 的应用准入，无需为排查立即换下 Magic8 `BKQ-AN00`** | [机型编号表](https://developer.honor.com/cn/docs/game_center/guides/jieruzhinan/jixing)用于查型号；[Video Kit 能力](https://developer.honor.com/cn/docs/11023/guides/introduction)、[接入指南](https://developer.honor.com/cn/docs/11023/guides/ai-video-enhance-guide)、[服务地区](https://developer.honor.com/cn/docs/11023/guides/support-regions)给出 MagicOS 7.2+、地区和使用条件，没有在本次资料中核到逐 SKU 能力表。Magic8 的荣耀框架收到公开开关，但测试包未命中 VPP 白名单；Google 探针另行判定不支持。Magic6/7 仍未实测，换机不能代替准入验证。 |
| **HUAWEI / 华为** | **Mate 40 Pro / 9000、Mate 40 / 9000E、P40 Pro / 990 5G、P30 Pro / 980**；另有 990/990E 的旧机可回报 | [AV Pipeline Codelab](https://developer.huawei.com/consumer/cn/codelab/HMSAV-Pipeline-video-super-resolution/)列五类麒麟及旧版 EMUI／HarmonyOS 条件；[视频管线细节](https://developer.huawei.com/consumer/en/doc/Media-Guides/video-super-resolution-pipeline-0000001110501562/)还按芯片与构建号区分。[Mate 40 Pro 规格](https://consumer.huawei.com/th/offer/shopee/mate40-pro/specs/) · [国行型号](https://consumer.huawei.com/cn/support/content/zh-cn15800963/) · [P40 Pro 规格](https://consumer.huawei.com/ke/phones/p40-pro/specs/) · [P40 Pro 型号](https://consumer.huawei.com/hk/support/content/zh-hk15785310/) · [P30 Pro 规格](https://consumer.huawei.com/th/phones/p30-pro/specs/)。按 SoC 和完整 build 收机，Mate 系列不同后缀不可通用；990E/980 是 25 fps 档。官方样例已构建，暂无实机增强证据。 |
| **vivo / iQOO** | vivo 从 Google 表借；厂商路线另借 **iQOO Neo9 Pro 印度版** | [iQOO 印度产品页](https://www.iqoo.com/in/products/neo9pro)的 MEMC＋超分限定支持的视频平台。用于确认指定应用和自研包的差别，不推断可独立开启、适用中国 ROM 或覆盖 vivo 全系。 |
| **OnePlus / 一加** | **OnePlus 11**（优先 OxygenOS 国际版） | [机型规格](https://www.oneplus.com/us/11/specs)和 [OxygenOS 14 手册](https://service.oneplus.com/content/dam/support/user-manuals/common/OxygenOS_14.0_User_Manual.pdf)列 Image sharpener。仅作为清晰度开关候选，未确认是重建超分或普通 APK 可主动调用。 |
| **realme / 真我** | **realme P4 5G、P4 Pro 5G、P4 Power 5G、GT 8 Pro**，先报地区及 realme UI 版本 | [官方支持页](https://www.realme.com/uk/support/kw/doc/2243782)列 AI Hyper Clarity 及适用机型；[印度 P4 产品页](https://www.realme.com/in/realme-p4-5g)也列此功能。系统功能与普通 APK 接入分别验证。 |
| **Qualcomm / 骁龙芯片线索** | **Galaxy S23（Snapdragon 8 Gen 2 / SM8550）**；同一台若型号在 Google 表，可兼跑 Google | [Qualcomm QtiVideoExt](https://github.com/qualcomm/android-on-snapdragon/blob/15517d711b0fba934458dda17c16d2c825610479/video/README.md)只足以安排查询真实解码器参数；参考 JSON 存在 `vendor.qti-ext-vpp-ais` 不代表真机开放了可用超分开关。 |
| **TECNO、Motorola、Lenovo、Infinix、itel** | 暂不要求 QA 专门借；现有 **TECNO KM9**、**Motorola XT2343-3** 可用于回退对照 | KM9 实测 Google `UNSUPPORTED`；XT2343-3 曾返回 `MISSING_SERVICES`、型号也不在名单。暂无这些品牌普通播放器主动开启系统视频超分的确证。 |

借到后，同机同片先做 **原画 → 只开目标增强 → 原画**。Google 路线要有实际增强帧才评分；厂商显示功能若取图点无法看到效果，记为不可判定。设备与已取得的测试证据见[Android 系统与厂商视频超分](Android系统与厂商视频超分)。

[返回「视频超分辨率」](视频超分辨率)
