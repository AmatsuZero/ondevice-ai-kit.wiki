# Android 系统与厂商视频超分

[Android 测试机型清单](视频超分辨率-Android测试机型清单)。页面含优先机型、完整型号和回传格式。

**本轮结论（2026-12-07）：系统 API 可行性已验证，可以结束这一轮预研。** 独立播放器已在本地 Pixel 9 Pro XL 得到真实 Google 增强画面并切回原画。Google 保留为实验选项，不作为 CMP 或 SDK 的默认播放路线；当前 CMP 维持原始硬解播放；独立实验播放器在增强不可用时回退原画。非 Pixel 设备用于后续覆盖验证，不是本轮退出条件。

**阶段记录（2026-11-30）：普通播放器可以在部分 Android 手机上请求系统提供的视频增强。Google Play services 是本次唯一在真机上观察到增强输出的接口。Demo 应默认播放原画，Google 路线继续实验。** 在已测 Pixel 9a 上，还没有证据表明它在运动实拍上优于双三次插值，也没有证明它能稳定呈现 30 fps。**2026-12-03 补充：** 本地 Pixel 9 Pro XL 后续确认模块已就绪，实际取得增强应用纹理，并完成同机第 24 帧的原画 / 增强 / 原画对照；结论仍限于这张候选帧。

**2026-12-07 补充：** Pixel 9 Pro XL 的 Google 预览维持约 143 秒后主动切回，采样热状态为 0。另一场带编号的实拍诊断取得 5 组无损同帧截图；Google 增强的亮度 PSNR 中位数为 **33.41 dB**，低于手机原画的 **35.76 dB** 和主机双三次的 **37.68 dB**。该画质结果限于这一份素材和指标。另一次用无标记实拍循环片做的长测中，Google 预览维持 **30 分 4 秒**，没记录到提前回退，最后按计划切回原画；这一场未量出逐帧掉帧率或功耗。

本页讨论播放中的视频增强。离线文件超分、自研着色器和 iOS 的对照见[视频超分辨率总览](视频超分辨率)。

## 普通第三方播放器能调用什么

| 路线 | 普通 App 能做什么 | 本次证据与使用决定 |
|---|---|---|
| [Google Play services · Surface 模式](https://developer.android.com/media/ai-enhancement/surface-mode-lifecycle) | 把 MediaCodec 解码输出接入增强会话的输入 Surface，单独请求视频放大，再输出到显示 Surface。 | Pixel 9a / Android 15 / SDK beta09 有真机对照。型号支持、模块就绪、实际输出是三道独立检查。任一步失败都应继续原画。 |
| AndroidX Media3 | 可通过增强会话装饰器接入 Google 服务。 | 无 GMS 模拟器上已验证失败后从保存位置恢复原画；未取得 Media3 路线的真机增强输出，不能把使用 Media3 的设备另算一遍。 |
| [荣耀 Video Kit](https://developer.honor.com/cn/docs/11023/guides/ai-video-enhance-guide) | 官方 HEVC 样例给 MediaFormat 设置 `honor.video.aisr.enable`，再配置解码器。 | 文档把 540p 归为自适应锐化；验证低清超分应另用 288p。已核地区表只列中国大陆，无海外零售机实测。 |
| [华为 HMS AV Pipeline](https://developer.huawei.com/consumer/en/doc/Media-Guides/video-super-resolution-pipeline-0000001110501562/) | 官方 Java 播放样例有开启与关闭增强的两条路径。 | 样例已编译，已核对成品有准备播放器和启停增强的调用。CMP Demo 现有 minSdk 26 无法合包；在 API 28 对照中完整视频配置净增 14.48 MiB。缺匹配华为真机；DevEco 模拟器不能证明麒麟处理器上的画质、帧率或海外可用性。 |
| [OPPO O1 超感画质引擎](https://www.oppo.com/sg/smartphones/series-find-x/find-x3-pro/) | 新加坡 Find X3 Pro 的清晰度开关适配相册、YouTube。 | 开发者资料提到解码后的 DSP 超分；自研包主动开关与海外准入尚未核实。MediaUnit 公开的 ROI 编码是另一项能力。 |
| [小米视频工具箱](https://www.mi.com/uk/support/faq/details/KA-733477/)及其他显示增强 | 部分机型的系统工具箱可以给指定播放器提供选项。小米英国资料提到 VLC，可作对照。 | 尚未证实自研 APK 有公开开关，或能取得系统处理后的帧。对 Samsung、MediaTek 等也不能用显示功能或 SoC 宣传折算 App 覆盖率。 |

本次未找到普通 Android APK 可跨厂商主动调用的统一视频超分开关。设备是 Android 15 或 16，本身不能说明它支持哪条增强路线。

## Pixel 9a：哪些差异已经量到

| 问题 | 同机对照 | 可以据此判断什么 |
|---|---|---|
| 合成静帧是否更接近参考？ | 同帧端侧原画 **24.64 dB**，Google 增强 **32.03 dB**；相同参考下的主机双三次 **35.81 dB**。 | 增强高于这次原画，低于这次插值对照。静帧仅测一帧；不同读图路径的几何也会影响分数。 |
| 连续播放的合成帧更接近高清吗？ | 25 个匹配源帧的 720p 录屏中，原画 **37.77 dB**、Google 增强 **35.18 dB**（各自中位数）；增强 0/25 胜。 | 单张应用截图的收益没有在这组系统录屏复现；两者不能混算，实拍仍待有效增强画面。 |
| 540p/30 编号片能否持续呈现？ | 无录屏、原片第 1–29 秒：原画 **840 / 28 = 30.00 次/秒**，增强 **764 / 28 = 27.29 次/秒**；关联呈现间隔 ≥55 ms 分别 **0 / 76 段**。 | 这是应用窗口与 SurfaceFlinger 关联的呈现事件。已提交的窗口帧虽均准时，仍存在长间隔。不能把差额直接称为面板丢帧。 |
| 运动实拍画质能打分吗？ | 同一个目标帧，两次原画一致；增强有 25 个可与源时间匹配的回调，但应用取回的 PNG 全透明。 | 增强实拍**不评分**。时间戳相符不能替代非透明且内容对齐的画面。 |
| 首次打开能立刻用吗？ | 历史五次冷启动有四次在 **4.841–24.242 秒**就绪，一次 **110 秒**内未就绪；本次另一次预约在 110 秒未就绪后，约五分钟的后续检查才返回已安装。 | 首播不能假定模块立即可用；110 秒超时不能判为安装失败，这些预约不能推算成功率。 |

[下载分阶段时间窗 CSV（约 14 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/f677fc6198a23e785e2111b17d813a68/pixel9a-stage-windows.csv)。复算呈现率：取 `stage=sfAssociated`、`fromSec=1`、`toSec=29`；比较无录屏原画 `a-trace` 与增强 `b-trace` 的 `events / 28`。`ge55ms` 为相邻事件间隔达到 55 ms 的次数。“呈现率”不能替代画质、音画同步、功耗或温升结论。

### 两次纹理更新相隔较久时，增强回调还在到达吗？

无录屏的 Pixel 9a 增强场中，有 76 段相邻 TextureView 更新相隔至少 55 ms，实际范围为 65.43–67.57 ms。**其中 67 段仍收到 Google 增强回调，40 段收到两个或三个；全部 76 段都收到了两次 MediaCodec 渲染通知。** 同一场另外 687 段较短间隔各收到了一个 MediaCodec 通知。无录屏原画对照的 839 段相邻更新没有长间隔，每段也都只收到一个 MediaCodec 通知。

| 两次纹理更新之间收到的 Google 回调数 | 0 个 | 1 个 | 2 个 | 3 个 |
| --- | ---: | ---: | ---: | ---: |
| 无录屏增强：长间隔（≥55 ms，76 段） | 9 | 27 | 34 | 6 |
| 无录屏增强：其余间隔（687 段） | 99 | 457 | 125 | 6 |

测量取原片第 1–29 秒。对每对相邻纹理通知 L、R，按应用在同一单调时钟上实际收到通知的时刻，统计 (L,R] 内的 Google 和 MediaCodec 回调。一次回调不保证产生一次可见的画面更新；这些通知无法定位哪一帧没有显示，也不足以把原因归给 GPU、调度或温控。录屏组单独保留，不与上表合并。

[下载逐事件、逐间隔 CSV 及 SQLite 复算脚本（约 99 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/d7f1c3363a9590a03e14c1f8bc2e6e54/pixel9a-texture-callback-intervals-20261201.zip)。附件含四场原始运行标识及回执 SHA-256。解压后运行 `sqlite3 :memory: < verify.sql`，前三项差异计数应均为 0。

## 同帧截图：原画、Google 增强和主机插值

### 合成测试片，第 60 帧（2.000 秒）

从同一张 1080p 参考画面的上、中、下三段各选一处边缘丰富的 160 × 96 区域，再从四条路径的完整 PNG 裁出相同坐标。选区只根据参考图确定。点击下方原图可以按像素查看。

| 选区（左上角） | 1080p 参考 | Pixel 原画 | Pixel Google 增强 | 主机双三次 |
|---|---|---|---|---|
| 上段 (1136, 16) | ![上段 (1136, 16) 参考](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/46613b58121b402eea393c7770859bd6/crop-1-reference.png) | ![上段 (1136, 16) 原画](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/9ff43bfdd7baffd64496049cbec2b07c/crop-1-original.png) | ![上段 (1136, 16) Google](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/f3476ade841835761ce4f972a7567487/crop-1-google.png) | ![上段 (1136, 16) 双三次](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/7012befe663699620d53366a08a1be94/crop-1-bicubic.png) |
| 中段 (1456, 360) | ![中段 (1456, 360) 参考](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/5514fafb3be2a92bfaf9f7c5afbda81c/crop-2-reference.png) | ![中段 (1456, 360) 原画](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/5f45adae2b7631f60c54b3728e096f7e/crop-2-original.png) | ![中段 (1456, 360) Google](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/2bd0a6fbbbc7161400e7bb975de73810/crop-2-google.png) | ![中段 (1456, 360) 双三次](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/05771aed6af4b4b3bdc1164fddb25797/crop-2-bicubic.png) |
| 下段 (1296, 816) | ![下段 (1296, 816) 参考](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/1f2e54e258f05cfc8086c1d3aaa57185/crop-3-reference.png) | ![下段 (1296, 816) 原画](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/e3a9c1305cc8ffe9cf95eec5e130727e/crop-3-original.png) | ![下段 (1296, 816) Google](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/b390272b06d941c81ad4695ba9525bad/crop-3-google.png) | ![下段 (1296, 816) 双三次](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/b88db8e3e29c38fbe751e32eebc6b74c/crop-3-bicubic.png) |

**下载完整 1920 × 1080 PNG：** [高清参考](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/5887bca9df36c3bde43a1caf884512bc/synthetic-reference.png) · [Pixel 原画 A / A′](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/696f65e01ce3f50fcc02dccbd32da9da/synthetic-original.png) · [Pixel Google 增强 B](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/b70763e470e1c26083a55f30fd4fa81f/synthetic-google.png) · [主机双三次](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/5b16f7aa8ed14e7982ba390be23d7446/synthetic-bicubic.png)。两次原画文件字节一致。上表 24.64 / 32.03 / 35.81 dB 来自完整图，不是裁切区域的分数；本图也不能代表运动画质。

### 连续播放的合成编号片：25 个同帧录屏与高清参考

**在 Pixel 9a 的这段 540p/30 合成片上，Google 增强没有把 720p 系统录屏变得更接近高清参考。** 25 个配对源帧中，增强的亮度 PSNR 全部低于同机原画；逐对差值中位数为 **−2.58 dB**（范围 −3.20 至 −2.19）。这回答的是播放和录屏整条路径上的结果。上一项应用纹理截图的单帧增益不能外推到这里；两项并非同一素材、输出尺寸或取图方式。

| 720p 输出，25 帧中位数 | 亮度 PSNR（dB，越高越好） | 亮度平均绝对误差（码值，越低越好） |
|---|---:|---:|
| 同机原画录屏 | 37.77 | 0.996 |
| 同机 Google 增强录屏 | 35.18 | 1.169 |
| 主机双线性插值 | 39.04 | 0.735 |
| 主机双三次插值 | 40.36 | 0.631 |

**配对和参考。** 先从原始 1080p 长测片重建 540p 输入：原工程的 `scale=960:540`、H.264 CRF 21、复制音轨命令，在 FFmpeg 9.0.2 下得到与存档逐字节相同的 2,501,076 字节文件（SHA-256 `e698bee8…fa67dcb`）。9.1 的重建不相同，未用作评分输入。编号版从该低清片生成。复用事先规定的每秒一个源帧号 `15 + 30k`；105、555、585、855、885 因缺失或重复排除，没有替补。其余 25 个编号在实际输入和两路原始录屏的码块中均独立解出。把高清参考故意错配到下一帧，25 次主机双三次的误差都变大。

从 1616×720 原始 H.264 录屏固定裁出 (168, 0, 1280, 720) 视频区域，比较区为其中 [16, 96, 1264, 624)，不含编号和边框。直接使用有限范围 8 位 Y 码值，PSNR 峰值按 255 统一计算；高清参考以双三次缩至同一尺寸。改用 Pillow BOX 缩参考，增强仍为 0/25 胜，中位差 −2.48 dB。主机插值从同一编号输入直接生成，未经过设备合成和录屏编码；不能据此给手机上的插值后端排名。

![第 15 帧同一区域的亮度：左上高清参考、右上 Pixel 原画、左下主机双三次、右下 Pixel 增强](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/f382de5302d670292db0146d88f0e76d/pixel9a-motion-pattern-frame015.png)

**怎么看图。** 第一个合格源帧是 15；只按高清参考的边缘强度选取同一 256×160 区域（720p 视频内左上角 784, 416），四幅均为原大小的灰度码值。表格按完整比较区评分，不按此局部评分。

[逐帧 CSV](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/8c34b7fcc05a6cd58ecab3940615ead4/pixel9a-motion-pattern-scores.csv) · [下载复核包：175 张无损裁图、源文件哈希、完整测量脚本与汇总（8.8 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/f7257828f471e663667aa0edb108e7e1/pixel9a-motion-pattern-evidence.zip)。解压后用安装了 Pillow 的 Python 运行 `python3 verify.py`，可从裁图重算两种参考、五条路径的 250 项结果。

**选型含义：** 这 25 个编号来自同一段合成片，不是 25 个独立场景。系统录屏还包含缩放和有损编码（原画约 6.01、增强约 6.78 Mbit/s），无法把差值全部归给增强算法，也不是手机物理面板或实拍运动的质量结论。现有证据支持 Demo 继续默认原画；下一次真机仍应在同场实拍中保留增强有效画面和原画对照。

### Pixel 录屏的帧间变化对照

为补充连续帧边界，复用了前一节同一批 Pixel 9a 合成编号录屏，不重新预约设备。只保留两路都能从画面唯一识别出源帧 `n` 与 `n+1`、且它们在各自录屏中相邻的配对；30 个预定位置中得到 **22 对**，其余 8 对剔除，没有用别的帧补齐。比较的是 720p 系统录屏裁剪区的亮度变化，减去高清参考相邻帧的亮度变化，再取绝对误差。不是面板扫描或感知闪烁分数。

按双三次参考缩放，22 对的残差 MAE 中位数为：原画 **0.5296**、Google 增强 **0.5962**，逐对计算“增强减原画”，其中位数为 **+0.0805**；22 对中增强均更高。把参考缩放改成 BOX 后，中位数为 **0.5976 / 0.6758**，逐对差值的中位数 **+0.0780**，方向不变。在参考相邻帧本身没有变化的像素里，输出变化达到 3 个亮度码值的比例中位数为原画 **0.266%**、增强 **0.461%**；这只能说明录屏结果的数字变化更大，不能单独证明用户能看到时序闪烁。

录屏帧间隔取自设备端录屏文件的时间戳：原画配对为 **29.089–47.900 ms**，增强为 **31.400–67.712 ms**，不能当作播放器呈现周期或真实 FPS。输入是合成编号片，系统录屏有缩放和有损编码；本对照不替代自然运动片、无录屏 SurfaceFlinger 配对、面板扫描、音频、功耗或 30 分钟稳定性验收。

[下载逐对时序变化数据和独立复算包（约 343 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/c3ef5d9e57bd2e532970c1e915b7f2f1/pixel9a-temporal-pairs.zip)。压缩包包含冻结协议、输入摘要、22 对的 CSV、逐对覆盖表、6 张第 15/16 帧亮度裁图和 `verify-spot.py`；解压后可在安装 Pillow 的 Python 中复核抽样算术。

### 运动实拍对照：为什么没有增强分数

![电影测试片第 24 帧，Pixel 9a 原画；这是应用纹理回读，不是系统界面截图。](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/e88b06e1c48ec3c2c5706a7cda58683a/motion-original.png)

**上图是原画 A：** 540p、24 fps 测试片，目标为第 24 帧（1.000 秒）；A 与 A′ 的 PNG 字节一致。**本次增强 B 没有可比较的画面：** 下载的原始 PNG 中，1920 × 1080 个像素的 alpha 全为 0。若图片查看器显示白色、黑色或棋盘格，那是透明背景，不能据此判断用户看到黑屏，也不能给增强画质打分。

[下载运动帧原画 A / A′](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/e88b06e1c48ec3c2c5706a7cda58683a/motion-original.png) · [下载增强 B 的原始全透明回读（PNG）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/73563fe1bf91bb348d13b7c3ef793b08/motion-google-readback.png)。

片源：《Tears of Steel》（2012），© Blender Foundation，来自 [影片分享页](https://mango.blender.org/sharing/)，许可 [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)。测试使用裁取的短片，经缩小、加黑边和重编码；此处展示播放器取回的一帧。合成测试图与电影片段分开评价。

**透明截图为什么不能直接转 RGB 评分（2026-12-01）。** 把高清第 24 帧的颜色保持不变、仅把全部像素设为透明，旧脚本仍判为“第 24 帧，完全匹配”：转 RGB 时丢失了透明信息。现在对这段不透明影片，先检查去黑边后的 1920×800 活动画面；有任何像素的 alpha 小于 255，就记为 `non_opaque_video_roi`，不输出 PSNR 或 MAE。上下黑边不影响判定。只接受原始 PNG，不要先转 RGB 或合成到背景色。

用 14 组离线输入复核：5 个曾被误判为可评分的构造样本全部被拒绝（含全透明、仅一个半透明像素及透明色）；有效区域完全不透明的 8 组输出与旧版逐字节一致，含应拒绝的错帧。另 1 组是上方真实 Pixel 增强回读，活动区域 **1,536,000 / 1,536,000** 像素全透明，仍不计分。两次原画都命中第 24 帧；本次没有新手机采样。[14 组逐项结果、输入和脚本摘要（JSON）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/80b1b81d012876337937ac8a32f56c99/pixel-motion-visibility-controls-20261201.json) · [修正后的匹配器及回归测试](https://github.com/AmatsuZero/ondevice-ai-kit/tree/76deaed578df9cb57852cd5f22141e9d5eaa6fe2/probes/android-google-sr-readback/scripts)。

**同帧评分为什么要先核对显示区域。** 重新从已归档的第 24 帧 PNG 计算亮度 PSNR：在同一 1920×800 活动区域，主机双线性为 **35.80 dB**、双三次为 **36.15 dB**、Lanczos 为 **36.05 dB**。Pixel 原画 A 和 A′ 均为 **23.30 dB**，增强 B 仍全透明，不评分。

仅改变主机双三次图的高度、保持顶边和参考图不动，1080 行的 **36.15 dB** 在 1072 行时降至 **23.13 dB**，在 1088 行时为 **23.90 dB**。单凭分数相近不能认定手机少显示 8 行：另一段编号片的 25 对录屏帧中，原画和增强都在正常高度下更接近各自的录屏。因此，下次原画、增强、重复原画都按采集时记录的视频矩形裁取；若几何不一致，分别报告，不按最高分事后缩放。[下载此帧基线、PNG 摘要、误差平方和及独立录屏对照编号（JSON）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/b8fb30c040761261d6f921c859c51f40/pixel9a-motion-frame24-controls.json)。

### 模块何时能用：Pixel 9a 的五次冷启动记录

五次探针均在 Pixel 9a、Android 15、GMS 26.44.32 上运行，初次查询模块均未安装。四次在启动后 **4.841、19.897、20.027、24.242 秒**写下模块就绪回执；另一次 **110.006 秒**超时，37 次查询都未安装，没有进入播放。不同预约可能分到不同实体，这些时间不能用来估算安装成功率或制定通用超时。

**下载完不代表能播。** 四次成功记录中，从下载完成回调到第一次查得 `isModuleInstalled() == true` 还隔了 **1.003–2.617 秒**；有两次在这段间隔内仍明确查得 `false`。另一次靠轮询查到 `true` 并结束，结束前未记录到 `onInstalled`。这是观测间隔，不是安装处理的精确耗时。下次先保存原画；增强组确认设备支持并独立查得模块已安装后才开播，之后还须分别核验增强回调和有效画面。模块超时归入“未就绪”，不能计作播放失败或画质不合格。

[下载五次原始事件的精简 CSV（序号、设备端相对时间、事件、返回值）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/c89352b553566d347ae906a63225cb4f/pixel9a-module-events.csv)。各场最后一行是另存的终态回执；GMS 运行状态、模块就绪与实际有效增强帧分别记录。

### 免费 Pixel 复测：模块可晚于 110 秒就绪，画面仍未验收（2026-12-01）

在原 `android-vsr-research` Spark 项目用 Pixel 9a / API 35 又做了三次有界预约。第一次在原画 A 截到四段时间区间后，Studio 于 **21:08:26** 记录 `Device disconnected due to high latency`；采集器因 ADB 断连终止，没有形成可评分的 A/B/A′。第二次只运行模块探针：GMS 为 `SUCCESS`、设备支持为 `true`，`onDownloadStart` 后进度为 0%，110 秒 watchdog 结束时仍未安装；没有开始播放。

第三次先核对系统默认 Wi‑Fi 为 `VALIDATED`，再请求模块。110 秒内同样只有下载开始与 0% 进度，轮询未见安装完成；Play services 日志显示 `MediaEffectEnhancement` 在待下载集合，`All downloaded: false`。**同一预约约五分钟后**，另一次只读查询返回 `isModuleInstalled=true`。这证明先前的超时不是“该机型不能安装”；没有记录到安装完成的精确时间，也不能仅凭系统网络验证或日志确定卡在 0% 的原因。

模块就绪后尝试运动实拍的原画 A → 增强 B → 原画 A′。A 的应用回执记录 `actual_route=original`、目标 PTS **1,000,000 μs**、`usable_paired_capture`；但主机读取该 PNG 超过 25 秒上限，B 与 A′ **均未启动**。本轮没有有效的增强画面、没有系统合成截图，也没有画质分数。云机会话已结束，ADB 不再列出该设备；下一次应先解决高延迟下同一 `runId` 的 PNG 传输与释放前系统取图，再消耗免费分钟。

[下载三次预约的模块事件、A 回执与传输错误（ZIP，7.9 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/58f769a778fd85efb45964d45174c203/pixel-vsr-evidence-20261201.zip)。SHA-256：`e055e6bfe8073b293b4d843b3262ff04704222ffa060bdeea20d56afd6b56fc4`。包内将后续 `MODULE_READY` 与 PNG 超时标为**根据命令输出转录**，未冒充为另存的原始设备文件；原始探针 JSON/JSONL、主机 A 回执及精简模块日志另列在清单中。

### 主机读图慢时，原画截图还能保住吗？（2026-12-02）

在同一台 Android 16（API 36）无 GMS 模拟器上两次实际播放《Tears of Steel》的同一段运动片，都在主机开始读取应用 PNG 前额外等 **16 秒**。旧采集器在等待期间持续截图，录到第 89 号（共 90 张），只留最后 24 张。按时间本应选择的第 9 号系统截图已经被删：应用原画 PNG 传输成功，系统截图拉取失败，流程停在 A。

改为**设备看到本次播放的终态 JSON 就停止滚动截图**。相同延迟下共录 13 张，保住了第 10 号截图：计入时钟读数的 10 ms 精度后，它至少比应用采样结束早 **2.74 ms**。先按时间选图，再按当场视图从 2400×1080 屏幕裁出 `(240,0)–(2160,1080)`，不缩放。系统截图和独立的应用纹理在有效画面内均完全不透明，两张图各自与 72 张高清参考比对，均命中**第 24 帧**（从 0 起，1.000 秒）。B 的模块检查返回 `GMS_UNAVAILABLE / SERVICE_INVALID (9)`，未开始增强播放，A′ 未运行。本次只验证主机慢读时原画可保留，未模拟云端断连，也没有测出增强收益。

**前一次设备信息更正。** 先前保存的 1,559,288 字节原画 PNG 来自**带 GMS 的 API 37 Medium_Phone**，不是本次无 GMS 的 API 36 模拟器。对那张既有 PNG 独立复核也命中第 24 帧。12 月 2 日查看原 Spark 项目时，Studio 显示已用 30 分钟、剩 0 分钟；当天这轮未预约 Pixel。待同项目有足够免费时间，再做真机原画 A → 实际增强 B → 原画 A′。

[下载两场时间记录、原始系统截图与应用纹理、匹配结果和复核说明（ZIP，3.05 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/e1d8bc8d58b4eb9ddf0009cc7aaa732a/android-vsr-slow-readback-20261202.zip) · [查看本次采集脚本及复现说明](https://github.com/AmatsuZero/ondevice-ai-kit/tree/c8234e932bf52205cc4b90d75db6d370c6d03657/probes/android-google-sr-readback)。ZIP SHA-256：`4a2e1ad6e09a2c775d6e2906bff22f7446b01616e4589ce694055264a5f60de4`。截图取自 Blender Foundation 的《[Tears of Steel](https://mango.blender.org/sharing/)》（[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)），沿用本页的裁段、缩小及加黑边输入。

### 在释放视频会话前验证屏幕截图

Pixel 9a 旧实验的 25 个 Google 处理回调与源 PTS 一一对应，但第 24 帧的应用纹理全透明，当时没有同场的屏幕截图。v2 探针先结束读图，再释放解码器、增强会话和输出 Surface，最后才写完成回执。因此，只在回执后截图，无法判断空画面是在释放之前还是之后出现。下午那次 Pixel v2 预约在模块就绪前超时，没有进入播放。

在独立 Android 16 无 GMS 模拟器上，用同一 v2 APK 做了三次方法验证。播放开始时即循环运行设备端 `screencap -p`，每张图前后各读一次 `/proc/uptime`；按[内核的 10 ms 截断精度](https://android.googlesource.com/kernel/common/+/refs/heads/android16-6.12/fs/proc/uptime.c)给结束读数加 10 ms。**先按时间**取结束上界早于应用 `sampling_end_mono_ns` 的最后一张，**再看画面**：在 72 张固定参考里匹配预定源帧，时间不足时不拿回执后的图替补。

| v2 播放路径 | 预定源帧（从零开始） | 选定截图最迟在采样结束前多久完成 | 画面核对 |
|---|---:|---:|---|
| 原画 | 24 | 142.45 ms | 命中 24，错设为 48 被拒 |
| 请求增强，实际回退原画 | 48 | 1.17 ms | 命中 48，错设为 24 被拒 |
| 原画重复 | 24 | 315.39 ms | 命中 24，与第一次的释放前 PNG 字节相同 |

三次的释放前截图、回执后截图和应用纹理均为 1920×1080、不透明，均命中各自的预定帧。这验证了在释放前取图的方法；三次 Google 处理回调均为零，不提供增强画质结论。下次有免费真机时沿用双路取图：只有增强路由、目标回调、释放前时间界和画面身份都成立，才把帧列为真机合成输出。真机若有屏幕边栏，先按当场视图几何识别视频区域；截图会扰动播放，不能用于测吞吐。

[下载逐次时间和帧匹配 CSV](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/bec7cc956add93835b3042e8c6aae20e/compositor-timing-control.csv) · [释放前原画帧 24（PNG）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/3579d3414b6b5fc7f67d9d49c2de2a14/avd-compositor-original-frame024.png) · [释放前回退帧 48（PNG）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/dff4df45097feb826ec6e090e3d9e1dd/avd-compositor-fallback-frame048.png)。截图取自 Blender Foundation 的《[Tears of Steel](https://mango.blender.org/sharing/)》（2012，[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)），使用上文的裁段、缩小及加黑边实验输入。

**宽屏有边栏时怎么取图（2026-12-01）。** 同一 v2 APK 在无 Google Play 服务的模拟器上以 2424×1080 横屏播放。三场播放结束后读取各自的 Android 视图层级，视频矩形均为 `(252,0)–(2172,1080)`，左右各留 252 像素。用这个矩形裁剪按时间选定的屏幕截图，不缩放、不平移，再与 72 张参考帧匹配：原画命中第 24 帧、请求增强但回退原画命中第 48 帧、重复原画命中第 24 帧。三个错帧对照均被拒绝，两次原画裁出的视频区域逐像素相同。三张截图完成时间的保守上界依次比采样结束早 298.99、116.75、333.61 ms。

第一次原画没有生成应用纹理 PNG，完成回执之后截到的画面也没命中第 24 帧，只有释放前的系统截图命中了它。其余两场回执后的画面虽仍命中，但不能作为释放前的证据。下次 Pixel 实验要分别记录应用取图是否成功、系统截图时间以及当场视频位置；不能把模拟器的 252 像素套用到真机。三场均无 Google 处理回调，本轮不评价增强画质或帧率。

[下载逐场回执摘要、画面匹配和像素摘要（JSON）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/21c743267b23aea55c1446a0da3704da/android-vsr-wide-control-20261201.json) · [宽屏原画第 24 帧（完整 PNG）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/b10166e42250c6ff9a4b7cde7bf44b85/android-vsr-wide-original-frame024.png) · [宽屏回退原画第 48 帧（完整 PNG）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/8af3e640e448a2b07eb0719914b58c4d/android-vsr-wide-fallback-frame048.png)。画面取自上文署名及许可的《Tears of Steel》实验片段。

**增强模块不可用，还能留下原画对照吗？（2026-12-01）** 本次把模块检查移到原画之后。Android 16 无 GMS 模拟器先播放运动实拍，在 2400×1080 屏幕上按当场视频区域裁剪；从 72 张参考中独立匹配，释放前截图命中预定第 24 帧（1.000 秒）。计入设备时钟的 10 ms 读数精度后，截图至少早于采样结束 45.2 ms。仅请求增强时才检查模块；该场返回 `GMS_UNAVAILABLE / SERVICE_INVALID (9)`，没有开始增强播放或截图，也没有执行第三场原画。第一场截图和收据均保留。

同一次读图里，原画的纹理更新通知可能还停在上一帧。为此，原画按设备时间选图，再用参考视频核对帧号；增强仍要求截图从目标帧的 Google 回调之后开始，并在释放前采样窗口内完成。这里仅验证了失败路径，Pixel 运动实拍的增强画质仍待真机对照。[下载本次完整原画截图、时间区间、帧匹配与模块状态（ZIP，1.56 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/45938459f0cb23620904ba40a242f34a/android-vsr-original-before-module-20261201.zip)。

复现这组实验所需的 Kotlin 读图探针、Google 模块检查工具、主机采集与帧匹配脚本，以及三段有署名的测试素材，已收录在研究分支的提交 `7a0aa00` 中。README 列出了两个 APK 的构建方法、历史签名对应的摘要和采集器支持的设备。[查看源码与复现步骤](https://github.com/AmatsuZero/ondevice-ai-kit/tree/7a0aa00b6aff8e5810e80dad48c1c022583f9dc1/probes/android-google-sr-readback)

### 五个研究探针的源码与复核（2026-12-01）

[五个项目的源码、构建命令和采集步骤](https://github.com/AmatsuZero/ondevice-ai-kit/tree/87a2cbd24d8c4053a66db2627423f2550da3ca78/probes/android-google-sr-readback)（提交 `87a2cbd`）。现在可以分别复现 Android 16 画质服务查询、原生 Surface 同帧取图、30 秒播放节奏、Media3 预览，以及 Media3 增强失败时恢复原画。它们都在研究分支，SDK 和 CMP Demo 的行为没有改变。

| 验证 | 实测结果 | 能说明什么 |
| --- | --- | --- |
| 从源码构建 | 用历史输入构建，五项都成功。框架、原生 Surface、Media3 恢复三个 APK 的 SHA-256 与历史包相同；另两个 APK 的 103 / 144 个条目逐项字节相同、签名证书一致，ZIP 条目顺序不同。 | 五个探针均可重建；其中两个不能声明整包逐字节相同。 |
| 从零生成测试片 | 换到独立目录，按 README 生成 960×540 编号片，读回第 0 到 899 帧，900/900 按序。五项均再次构建成功，四个用片 APK 内的素材与新输入逐字节相同。 | 900 帧是对输入文件的检查，不是设备呈现了 30 fps。 |
| Android 16 画质服务 | 无 GMS 的 API 36 手机模拟器返回 `manager=ABSENT`，全局状态和超分参数均为 `UNKNOWN`。 | 这个系统镜像无法实测框架增强；不能外推到其他手机或电视。 |
| Media3 回退原画 | 第一次在 0 ms 收到 `ACTIVITY_STOPPED`，没有截图。确认设备解锁、前台就绪后重测：3015 ms 保存位置，增强因不支持而回退一次；三张图帧号依次为 **92 → 91 → 128**，三个播放器实例全部释放。 | 这次恢复后能继续播放。播放器报告 `STATE_ENDED`，终点为 **30005 ms**；协议要求恰好 30000 ms，只有这一项未过，故整体验收仍为 **false**。5 ms 是终点位置偏差，不能用来衡量卡顿。 |

**恢复过程三张截图**（从左至右：切换前、回退后暂停、恢复播放后；合成测试片，非 Pixel 超分对比）：

![无 GMS 模拟器中恢复前后的三个画面：第 92、91、128 帧](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/f0241c279ba37b9f656cdaef44ccd537/media3-fallback-frames-20261201.png)

[下载原尺寸截图、运行事件、逐帧 CSV 和构建摘要（ZIP，约 376 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/e8b56b225fd124d316d38bf880977929/android-platform-probes-20261201.zip)。按包内 README 和源码中的校验脚本可独立重算，本次从打包后的截图复算，结果 JSON 与原件逐字节一致。包内也单列两场历史复核：终点分别为 30044 / 30049 ms，按同一协议也没有通过终点判定。**Pixel 9a 的运动实拍原画 → 增强 → 原画仍待同帧真机对照。**

## 播放样片：Pixel 原画、Google 增强与实拍输入

前两段来自 Pixel 9a（Android 15）播放同一条 960×540 编号测试片时的两次系统录屏。两段都从源帧 315 播到 495，约 6 秒。左上方黑白条是帧号；视频只保留实际播放区域（1280×720），保留各自原有的帧间隔。录屏本身会改变节奏，两段也经过重新编码：可以用来核对播放内容，不能据此比较画质、吞吐或物理掉帧。

### Pixel 9a 原画录屏

播放器关闭增强，显示 540p 编号测试片。

[![点击封面打开：Pixel 9a 原画录屏](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/979fca09e9388e969bb5f7e8ba6af2c3/pixel9a-original-poster.png)](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/40f9b45baa8b207f3c9abb07b659c577/pixel9a-original.mp4)

[打开或下载 MP4 · 1280×720 · 约 6 秒 · 0.97 MB](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/40f9b45baa8b207f3c9abb07b659c577/pixel9a-original.mp4)

### Pixel 9a Google 增强录屏

同一台手机、同一段输入，播放器启用 Google 增强。

[![点击封面打开：Pixel 9a Google 增强录屏](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/4c5bf2cdd71a71575c6157df6fa34ac1/pixel9a-google-poster.png)](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/eec911b4c5d4ab9545ff70ec3204f9d9/pixel9a-google.mp4)

[打开或下载 MP4 · 1280×720 · 约 6 秒 · 1.12 MB](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/eec911b4c5d4ab9545ff70ec3204f9d9/pixel9a-google.mp4)

### 运动实拍输入：《Tears of Steel》

这是送入播放器的 960×540、24 fps 测试片。实拍增强的纹理读图全透明，目前没有可用于比较的增强输出视频。

[![点击封面打开：运动实拍输入：《Tears of Steel》](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/479a48f72921bcff5b4e9a332f559963/tears-of-steel-input-poster.png)](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/6ae73ca85af6611bdf8fcfcd9fed5c76/tears-of-steel-input.mp4)

[打开或下载 MP4 · 960×540 · 3 秒 · 0.42 MB](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/6ae73ca85af6611bdf8fcfcd9fed5c76/tears-of-steel-input.mp4)

实拍片段来源：© Blender Foundation，《[Tears of Steel](https://mango.blender.org/sharing/)》（2012），[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)。本实验截取 3 秒、去声、加黑边、缩小并重新编码。

## 海外借机：同名手机可能是不同型号

**第一选择是 OPPO CPH2813。** [印度 Reno15 Pro Mini 5G](https://www.oppo.com/in/smartphones/series-reno/reno15-pro-mini/specs/) 和[越南 Reno15 Pro 5G](https://www.oppo.com/vn/smartphones/series-reno/reno15-pro/specs/)都是这个型号；[印度 Reno15 Pro 5G](https://www.oppo.com/in/smartphones/series-reno/reno15-pro/specs/) 却是 **CPH2811**。两款印度机器都用 Dimensity 8450，但只有 Mini 命中 Google 增强客户端的 beta09 / beta10 型号清单。能借两台就用同片验证增强和原画回退；若只有印度 Pro，不把它当作 Google 正例。借机时记录系统读出的型号和地区 ROM。

| 备选 | 已知事实 | 仍要验证 |
|---|---|---|
| 美国 Galaxy S25，SM-S931U1 | [Samsung 官方更新说明](https://doc.samsungmobile.com/SM-S931U1/032541250224/eng.html)列出了准确型号，Google 两版清单均命中。 | 模块能否就绪并产生增强帧。不能据此认定 Samsung 自有增强可以由 App 控制。 |
| vivo V60，V2511 | [vivo 俄区零售规格](https://ru.vivo.com/smartfony/72532/smartfon-vivo-v60-12-512-gb-5g-gray/)确认 V2511、Snapdragon 7 Gen 4 和 V60 的对应关系。 | 其他地区销售的 V60 须核对当地型号；本次没有真机结果。 |

**筛选口径（2026-11-30）。** 将 SDK 清单与 [Google Play 官方认证目录](https://support.google.com/googleplay/answer/1727131?hl=en)的 **Model** 列转小写后精确匹配：beta09 为 **126/142** 个型号键，beta10 为 **130/147** 个。后者对应 132 条认证记录；例如同一 CPH2813 有两种商品名。17 个未匹配键保留为未知。反过来，已测的 TECNO KM9、XT2343-3 虽在 Play 目录，都不在这两版 SDK 清单里。此处数的是型号，不是用户，也不是已验证的设备数。

[下载全部型号、未匹配键和阴性对照（CSV，约 8 KB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/61b634f80e8b0090a5e027bc3727c62e/google-enhancement-play-models-20261130.csv)。原表更新于 2026-11-29，原始 UTF-16 CSV 的 [Google 对象版本](https://storage.googleapis.com/play_public/supported_devices.csv?generation=1795953874070688)已核对 SHA-256。逐条表中 `scope=sdk` 是增强 SDK 名单，`scope=control` 是额外对照；不要将两类合计成支持数。

### 荣耀：同一段实拍，288p 测超分、540p 测锐化

[荣耀 Video Kit 接入指南](https://developer.honor.com/cn/docs/11023/guides/ai-video-enhance-guide)的示例在配置 HEVC 解码器前设置 `honor.video.aisr.enable`。指南将不高于 360p 的输入列为智能超分，又将 360p–720p 列为自适应锐化。两段区间在 360p 相交，因此选 288p 与 540p 分别验证。[超分能力说明](https://developer.honor.com/cn/docs/11023/guides/introduction)列出 MagicOS 7.2 及以上，[服务地区表](https://developer.honor.com/cn/docs/11023/guides/support-regions)只列中国大陆。用于 CMP 实时超分的 [CodecPlayer](https://github.com/AmatsuZero/ondevice-ai-kit/blob/a18d1366e95565382ca5dc56b493cae5df4a89a1/examples/android-realtime-sr/src/main/kotlin/io/ondeviceai/realtimesr/CodecPlayer.kt#L80)则选择 AVC 视频和 AAC 音轨。官方 HEVC 路径和当前宿主所需的 AVC 路径须分别实测。

下表可直接下载同一段运动实拍的四份输入。**分数是未启用任何手机增强时的主机双三次基线**：每一帧和同帧高清原片相比，表中为 72 帧亮度 PSNR 的中位数。即使同分辨率，换用另一份编码文件也会改变分数；因此一次「关 → 开 → 关」须使用同一文件。

| 输入及设备验证目的 | 官方示例编码 HEVC | CMP 当前编码 AVC |
| --- | --- | --- |
| 512×288 · 验证低清超分 | [288p HEVC MP4](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/d1cbc19cd789a4bac86b00743fa49b1b/motion-288p-hevc.mp4) · 34.09 dB | [288p AVC MP4](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/c9dec2b1d59d905c1a96b9b1623bd080/motion-288p-h264.mp4) · 33.80 dB |
| 960×540 · 验证自适应锐化 | [540p HEVC MP4](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/fabf8b723b3e9223c50f0c3efc7a4842/motion-540p-hevc.mp4) · 38.51 dB | [540p AVC MP4](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/4255e05c805e41f1ec53b5fdf7afce61/motion-540p-h264.mp4) · 38.07 dB |

**第 24 帧（1.000 秒），同一处细节。** 从左至右：高清参考、288p HEVC、288p AVC、540p HEVC、540p AVC。都是主机解码的亮度图。显示裁块固定为原尺寸 320×180，未用裁块挑分或计分。

[![第 24 帧主机亮度对照：参考及两种分辨率、两种编码](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/30bf4a35126456d79807a44c1ce6f794/honor-host-frame024.png)](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/30bf4a35126456d79807a44c1ce6f794/honor-host-frame024.png)

**怎么复核。** 每个 3 秒文件内的 72 个显示时间戳均为 `n/24` 秒。主机将每帧双三次放大，在排除信箱黑边后的 1920×800 区域比较 8 位 Y 码值，PSNR 峰值取 255。另用缩略图在全部 72 张高清参考中寻找误差最小的一张，四组共 **288/288** 唯一匹配预期帧号。逐帧误差换算的 PSNR 与 FFmpeg 独立计算的 Y 分数全部在 0.0051 dB 以内。[下载逐帧 CSV、独立复算结果、第 24 帧无损亮度参考、输入摘要和复核步骤（ZIP，约 541 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/3cea743caa320b68059835fe76f7c02f/honor-sr-input-evidence-20261201.zip)。素材取自 Blender Foundation 的《[Tears of Steel](https://mango.blender.org/sharing/)》（2012，[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)）第 51–54 秒，加黑边、缩小、重新编码，音轨为合成静音。

**2026-12-07 本地真机：荣耀 Magic8 国行未验证到增强。** 型号 `BKQ-AN00`，MagicOS 10.0.0.170、Android 16 / API 36。使用独立普通 debug APK，针对上述三个相同输入各按 `honor.video.aisr.enable=0 → 1 → 0` 重新配置同一个硬件解码器，并在普通 SurfaceView 保留第 24 帧（PTS 1,000,000 µs）。9 场均回报第 25 个输出缓冲为目标帧；9 张 2760×1256 的无损截图均在 72 帧中独立匹配到第 24 帧，且有效区域不透明。每组内 3 张完整 PNG 字节一致。

| 输入 | 解码器 | 同组 3 张 PNG 的 SHA-256 前缀 | 观察 |
| --- | --- | --- | --- |
| 512×288 HEVC | `c2.qti.hevc.decoder` | `848dcc3f8c38a944` | 未观察到超分 |
| 960×540 HEVC | `c2.qti.hevc.decoder` | `b3b9a26e84501852` | 未观察到锐化 |
| 512×288 AVC | `c2.qti.avc.decoder` | `7fe920c592b4bf2b` | 未观察到超分；仅作兼容性对照 |

**同机定位：荣耀框架收到开关；测试包未命中 VPP 白名单。** 按[荣耀官方示例的解码器创建方法](https://github.com/HONORDevelopers/VideoKit-demo/blob/e08f9ec6b12d8e9fb37812d53e03d84d8c73013f/app/src/main/java/com/hihonor/videokit/sharpen/SharpenActivity.java#L171-L184)，在原探针中只把按名创建改为 `MediaCodec.createDecoderByType`，288p HEVC 三场仍选中 `c2.qti.hevc.decoder`，且三张 PNG 仍与上表的 288p SHA-256 一致。追加一次日志对照，在荣耀 `HnAVStageEnhancements` 处观察到：

| 观测项 | 关 A | 开 B | 关 A′ |
| --- | --- | --- | --- |
| 框架读到的 `aisr is` | 0 | 1 | 0 |
| 测试包 `research.vsr.honor` 的 `isInVppWhiteList` | 0 | 0 | 0 |
| 初始 `VPP mode` / `mIsPowergenieDisableVpp` | 0 / 0 | 0 / 0 | 0 / 0 |

三场均出现 `CCodecConfig: no c2 equivalents for honor.video.aisr.enable`。它只说明标准 Codec2 映射表没有这个键，不能用来断言荣耀框架没收到请求；日志已证实框架读取了 0、1、0。当前最明确的卡点是此构建上测试包未命中 VPP 白名单。未取得白名单内应用作正对照，不能断言它是唯一条件，也不能外推硬件不支持。该机枚举到 Qualcomm AISR 私有参数，但本次没有启用私有接口。

荣耀 Video Kit 的[应用注册](https://developer.honor.com/cn/docs/11023/guides/app-registration)和[协议签署](https://developer.honor.com/cn/docs/11023/guides/agreement-signed)要求在开发者平台登记签名证书指纹，并为应用启用「视频服务」。公开文档未确认这些操作是否会给 AISR/VPP 自动下发白名单、是否需要额外审核，或明确 Magic8 国行各版本的适用范围。优先向荣耀确认应用准入和可测试包，再在同一台 Magic8 做正对照；先换机无法区分机型与应用准入。

**Google 路线单独验证。** Google Play 服务 26.45.31 的基础检查通过，但 beta09 探针的设备支持判定为 `DEVICE_NOT_SUPPORTED`，没有尝试下载模块或创建会话。研究 APK 已卸载。当前没有依据把这台 Magic8 作为任一路线的增强正例或为其修改 Demo。

### 小米 17 Pro 国行：Google 路线的借机筛查（2026-12-07）

本地 USB 真机为 `25098PN5AC`（`pandora`），Android 16 / API 36，HyperOS `OS3.0.319.0.WBLCNXM`。已安装的 Google Play 服务是 `26.04.38`，但系统将其及 `com.android.vending` 列为停用。普通 beta09 APK 安装、启动和终态回读通过；`GoogleApiAvailability` 返回 code 3 / `SERVICE_DISABLED`，探针终态为 `GMS_UNAVAILABLE`。未走到运行时设备支持检查，也未请求下载模块或启动增强会话。另按实际型号核查 beta09 / beta10，均未命中。探针已卸载，系统设置未改。该结果不评价小米自有视频工具箱或超分。

### OPPO：系统相册能增强，自研播放器也能用吗？

**有已适配的第三方播放器，但尚未核实普通海外 APK 如何主动开启超分。** [新加坡 Find X3 Pro 产品页](https://www.oppo.com/sg/smartphones/series-find-x/find-x3-pro/)的注 9 把两项开关分得很清楚：画面清晰度增强（Video Image Sharpener）列出相册和 YouTube；色彩增强只列 YouTube。[中国 Find X3 系列产品页](https://www.oppo.com/cn/smartphones/series-find-x/find-x3-series/)的注 11–13 则列出相册、腾讯视频、优酷等已适配超清增强的应用。不要把中国区应用名单套到海外 ROM，也不要用色彩或对比度变化证明超分生效。

| OPPO 资料入口 | 公开资料能证明什么 | 对自研播放器的意义 |
|---|---|---|
| [O1 超感画质引擎：开发者社区技术说明，2021-04-14](https://open.oppomobile.com/bbs/forum.php?mod=viewthread&tid=3682) | 文中以 Find X3 为例，说明视频经高通解码后再做超分、再渲染；[架构图](https://openfs.oppomobile.com/open/bbs/attachment/202104/14/e78bf4ecf57e8d2f02f0080982d9e6ca.jpg)把超分标在 DSP。480p 改善到接近 960p 是厂商描述。 | 文中称使用 Android 标准接口，但未指明调用方法、能力查询或包名准入，也未说明 App 能读回处理后的帧。不能据此写一个通用 MediaCodec 开关。 |
| [MediaUnit 开发者服务](https://open.oppomobile.com/newservice/capability?pagename=mediaunit) | 有申请入口；页面给出的开发指南是 K 歌耳返和视频 ROI 编码。后者在直播或通话**编码时**改善指定区域。 | 这个申请入口没有注明授予**播放时**的视频超分。 |
| [AI Unit / AI Boost 视频算法及接入资料](https://open.oppomobile.com/newservice/capability?pagename=ai) | 官网将超分列入视频算法。2020 年 12 月的 AI Unit 2.0 业务说明也列出它，同时说明该次公测只先开放部分视觉能力。核对包目录中的 17 个算法指南分类，视频项是风格化；对应示例传入 Bitmap 做风格转换。 | 这份历史资料没有给出专门的播放超分接入指南。AI Boost 指南讲的是加载和运行模型。两者都不能代替当前海外播放 SDK、样例和授权。 |

**开发者服务曾有明确地区限制。** [OPPO 2020 年开发者大会英文公告，注 1](https://www.oppo.com/en/newsroom/press/oppo-elevates-multi-device-Intelligent-experiences-in-collaboration-with-partners-and-developers/)写明：当时公布的七个引擎中，除 CameraUnit 和 Hyper Boost 外，其余仅在中国提供；这包括 MediaUnit 和 AIUnit。这个历史条件不能当作今天的海外政策，也不与新加坡零售机的相册／YouTube 增强功能矛盾。申请前仍需确认具体引擎、国家／地区和 ROM。

**怎么借机。** 要验证 OPPO 自有能力，可找[新加坡 Find X3 Pro，CPH2173](https://www.oppo.com/sg/smartphones/series-find-x/find-x3-pro/specs/)，记录实际 ColorOS 版本。先关闭色彩增强，用系统相册播放同一段本地 480p 片，比较清晰度开／关；再在普通研究 APK 里做同样的开／关对照。相册也观察不到差异时，该轮无从判断 App 准入。若相册有差异、研究包没有，只能记录该型号、该 ROM 和该包的结果。应用取帧与屏幕实际展示分别判断。若要测的是 **Google** 接口，CPH2173 不在本次研究的 beta09、beta10 型号表中，应优先找前文已核对的 CPH2813。

**选型：** OPPO 的系统功能有厂商证据（E1）；自研海外播放器主动调用的开放状态仍为 UNKNOWN，不计入已确认覆盖。下一步向厂商核实具体 API/版本、国际 ROM、包名或签名准入，以及能否将输出交回自有 Surface。本轮未提交申请。[下载核验记录：来源、文档摘要校验值、接入包目录范围与型号对照](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/d35fb72239941be1b2a923372b341bb7/oppo-video-enhancement-sources.json)。

### 三星 ProScaler：显示能放大，播放器能否控制？

在首发的 Galaxy S25、S25+、S25 Ultra 三款中，三星[英国产品页](https://www.samsung.com/uk/smartphones/galaxy-s25/)明确写明 S25+ 和 Ultra 有 ProScaler，基础款 S25 没有。三星称它能改善显示缩放，最高可达 QHD+，取决于屏幕分辨率设置。[发布说明及脚注 11、12](https://news.samsung.com/global/samsung-galaxy-s25-series-sets-the-standard-of-ai-phone-as-a-true-ai-companion)里的「提升 40%」来自相对 Galaxy S24 系列的厂商 PSNR 测试，不是同一台手机开启和关闭 ProScaler 的差值，也不能用作 Demo 的画质成绩。

[三星的 Video brightness](https://www.samsung.com/us/support/answer/ANS10001572/)调节亮度和色彩，不是 ProScaler 的独立开关。在本次核查的[Galaxy 移动 SDK 入口](https://developer.samsung.com/mobile/galaxy-sdk-getting-started.html)及上述产品资料里，未找到普通 APK 请求 ProScaler、读取当前启用状态或取回增强帧的接口。**证据 E1：机型显示能力有官方资料；自研播放器主动接入、在该包播放时是否生效及所在的取图位置均为未知。** 基础款 S25 即使命中 Google 增强客户端名单，也不能作为三星 ProScaler 的正例。

**借机决定。** Pixel 9a 的实拍复测仍优先。若另有免费时间做跨品牌的 Google 实验，已有目录中的 S25+（`pa2q/36`）兼具两条资料线索，可在同次预约记录实际 SKU、系统分辨率、应用视频矩形和取图方式。要评价三星本身，须固定播放器、片源、显示模式并取得可验证的独立开关或厂商诊断；只切 FHD+/QHD+ 会同时改变输出像素数，不能隔离 ProScaler 的作用。如果手上只有云机串流或应用截图且取样位置未知，结论记作「本次不可判定」，不单独消耗 Spark 分钟比较这两档。

### Snapdragon：能力查询可能读到随包的参考配置

Qualcomm 官方 [QtiVideoExt](https://github.com/qualcomm/android-on-snapdragon/blob/15517d711b0fba934458dda17c16d2c825610479/video/README.md)提供编解码扩展及能力查询。检查固定提交 `15517d711b0f` 的 [SM8550 / kalama 参数文件](https://github.com/qualcomm/android-on-snapdragon/blob/15517d711b0fba934458dda17c16d2c825610479/video/libraries/QtiVideoExt/src/main/assets/QMediaCodecCapabilities_sm8550_kalama.json)，18 个编解码器条目中，12 个解码器条目列有 `vendor.qti-ext-vpp-ais`；其中包括 mode、width、height 等字段。**这给出下一次骁龙借机可查的线索，还不能认定已找到普通播放器的超分开关。** `mode` 只有字符串类型、范围 ANY 和空 values，没有列出可用字符串；这份文件也没有说明 AIS 与超分的对应关系、缩放倍率、画面输出或权限合同。secure 解码器名字出现在表内，也不能据此推断 DRM 增强可用。

**先确认查询来源。** [能力查询实现](https://github.com/qualcomm/android-on-snapdragon/blob/15517d711b0fba934458dda17c16d2c825610479/video/libraries/QtiVideoExt/src/main/java/qti/video/QMediaCodecCapabilities.java#L52)会在提供 Context、且随包文件名匹配 `Build.BOARD` 或 `Build.SOC_MODEL` 时直接读取内置 JSON。该 JSON 的目标是 Android 13 的 SM8550 开发构建；在零售机上看到这些结果，可能只是读取了参考表。另一路实时查询先要求解码器暴露两个 `vendor.qti-ext-caps-query-*` 参数，再通过配置与输出格式取回范围；它不是每台骁龙都保证具备的能力。

**S23 上怎样判读 `ais.mode`？** 在主机 JVM 上，把 SM8550 固定参考表的 12 个 AIS 解码器条目分别交给原版 Qualcomm Java 解析器；没有连接手机或调用编解码器。12 次输入都是字符串、`ANY`、空列表。虽然 getter 的注释说返回 `ANY`，[实际解析分支](https://github.com/qualcomm/android-on-snapdragon/blob/15517d711b0fba934458dda17c16d2c825610479/video/libraries/QtiVideoExt/src/main/java/qti/video/QMediaCodecCapabilities.java#L668-L683)会把它改为 `RANGE`，再用[写在 Java 里的上下界](https://github.com/qualcomm/android-on-snapdragon/blob/15517d711b0fba934458dda17c16d2c825610479/video/libraries/QtiVideoExt/src/main/java/qti/video/QMediaCodecCapabilities.java#L797-L811)生成 `0..255`。12 次 getter 都返回 `STRING / RANGE / 0..255`，枚举列表为 null。作为对照，同一批条目的 `ais.width` 保留 `FLOAT / ANY`，`ais.bypass` 读出参考表明列的整数范围 `0..1`。因此，看到 0–255 不能当作 256 个可选模式，更不能猜测哪个数表示超分；这次也没有获得任何已命名的模式值。

**能力查询要使用独立解码器。** 在[实时查询分支](https://github.com/qualcomm/android-on-snapdragon/blob/15517d711b0fba934458dda17c16d2c825610479/video/libraries/QtiVideoExt/src/main/java/qti/video/QMediaCodecCapabilities.java#L552-L605)，若把已有的 `MediaCodec` 传给包装层，它会在检查两个查询参数之前就调用 `reset()`，支持查询时还会重新配置。即使查询结果是“不支持”，也不能假设原播放会话还能继续。实机先在独立实例枚举参数，记录来源和完整参数名；不要把正在播放的解码器交给范围查询。

**Galaxy S23 的两个验证目标。** Studio 云目录列有 `dm1q/35`。同代号的 7 个 Play 型号中，6 个列入 Google beta09 与 beta10 清单，只有 `SM-S911C` 两版均未列入。实机先记录 `ro.product.model` 和 SoC。七种型号均可调查骁龙解码器扩展，Google 模块另按实际型号探测。[云设备与 Play 型号对照（CSV）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/dc9900dc5c068cdc5f4f75d011513979/android-streaming-sr-models.csv) · [Qualcomm 对 Galaxy S23 系列芯片的说明](https://www.qualcomm.com/news/releases/2023/02/qualcomm-and-samsung-partner-to-bring-the-fastest-snapdragon-eve)

**用普通应用查实际解码器。** 在 Galaxy S23 上打开 Codec Info 2.9.0，选择 AVC 或 HEVC 解码器详情，记录解码器名称和 *Supported vendor parameters* 下的完整键名。该版本在 Android 12 及以上按名称创建 `MediaCodec` 并读取 `getSupportedVendorParameters()`。源码在返回空列表或查询抛出异常时都会省略这一栏，因此缺栏应记为“未取得参数清单”。已核对发布 APK 摘要、签名与 DEX 中的 API 调用。实机参数、合法模式值和同片增强画面仍待采集。[查询源码](https://github.com/Parseus/codecinfo/blob/5861d22af1885afacde3d853a91645deb8006294/app/src/main/java/com/parseus/codecinfo/data/codecinfo/CodecUtils.kt#L371) · [上游发布包](https://github.com/Parseus/codecinfo/releases/tag/release_2.9.0) · [核查摘要（JSON）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/9ea009d72053b2d44c11af61a4ed6cb1/codecinfo-inspection.json)

拿到骁龙真机时，先记录实际型号、ROM 和所用解码器，再独立读取 [MediaCodec 的实际厂商参数清单](https://developer.android.com/reference/android/media/MediaCodec#getSupportedVendorParameters())，并标明后续范围查询来自静态文件还是设备。若只读到参考表，保留为资料证据；有实际参数后仍需取得合法取值和处理合同，再做同片开关对照。当前没有骁龙真机结果，不能据此扩大已确认覆盖率。

[下载源码核查摘要、18 个条目及文件 SHA-256](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/635ebf2ced37e1dec05d582700ef7a32/qualcomm-vpp-source-inspection.json)。

### 云真机：先找哪台（2026-11-30）

**如有免费余量验证非 Pixel 机型的 Google 增强，在 Android Studio 里先找 Galaxy S25+ 的 `pa2q/36`，其次找 Galaxy S24 的 `e1s/36`。** 下表把[Google 云设备目录](https://docs.cloud.google.com/developer-device-platform/device-catalog)和[官方 Android CLI](https://developer.android.com/tools/agents/android-cli/commands/device_remote)的代号对应到 Play 认证型号，再核对当前研究 APK（beta09）和 beta10 的清单。斜线后是 Android API 级别。两版 SDK 对表内这些候选给出的型号匹配结果相同。

| 要在 Studio 找的机型 | 型号证据 | 对下一次实验的意义 |
|---|---|---|
| Galaxy S25+ · `pa2q/36` | 同代号的 6 个 Play 型号全部命中：SM-S9360、SM-S936B、SM-S936N、SM-S936U、SM-S936U1、SM-S936W。 | 首选。另一个同名条目 `pa2qxxx/36` 没有精确代号匹配，不能借用这六个型号的结论。 |
| Galaxy S24 · `e1s/36` | SM-S921B、SM-S921N 均命中。 | 首选没有库存时选它。名字相同的 `e1q/36` 仅 4/6 命中，拿到后要先看型号。 |
| Xiaomi 14 · `houji/35` | 同一代号有 23127PN0CG、23127PN0CC，仅前者命中。 | 若要在与 Pixel 9a 同一 Android API 级别测试另一品牌，先核对后缀。CC 版可测回退，不能替代 G 版验证增强。 |

官方 CLI 1.1.16919734 的 `device remote models` 返回 199 个代号/API 组合。与网页目录交叉核对后，158 条属于非 Google 品牌的 Android 实体手机，且列有串流功能。其中 11 条的已知 Play 型号全部命中、10 条部分命中、93 条能映射到 Play 但没有型号命中、44 条无法按厂商和代号精确映射。数量按**代号/API 组合**统计，同一手机不同系统版本可占多条；无法映射保留为未知。CLI 本次只列到 OPPO A38 和 A79 5G，没有 Reno15 或 vivo；[Studio 也提供厂商设备实验室](https://developer.android.com/studio/run/android-device-streaming#available-devices)，所以这不排除其他借机渠道。

这是选机顺序，不代表 Spark 项目实时有库存，也不证明厂商自有 API 或 Google 增强可用。北京时间 **2026-12-01 10:59**，在 Android Studio 的 Configure Device Streaming 窗口重新核对：项目 `android-vsr-research` 为 Spark Plan，显示 **28 mins used**。按该套餐的 30 分钟月额度估算还剩约 2 分钟，不够本次运动实拍三场对照，因此未预约。下次先在 Studio 核对免费余量；拿到设备先用 `adb shell getprop ro.product.model` 核对实际型号，再查 GMS 增强模块，最后用同片原画／增强对照确认有可见的增强输出。若拿到未命中型号，记录回退并及时归还。

**换实验室不会多一份免费时长。** [Firebase 的 Spark 配额](https://firebase.google.com/docs/test-lab/usage-quotas-pricing)是每个项目每月 30 分钟；[Android Studio 官方说明](https://developer.android.com/studio/run/android-device-streaming)说明除非另有标明，Samsung、OPPO、Xiaomi 等合作实验室的分钟也计入 Device Streaming 用量。设备出现在目录里，不等于项目已获得该实验室准入；首次使用可能需项目所有者接受条款。

**何时再看余额。** 本机 Android Studio（build `262.10968.63.2622.17032966`）按洛杉矶当地每月 1 日零点开始统计月度用量。对这次换月，即 **北京时间 2026-12-01 16:00**。离线直接调用随 Studio 安装的客户端：北京时间 12 月 1 日 00:00 和 15:59:59 仍归入 11 月，16:00:00 和 16:00:01 归入 12 月。复核入口是 `directaccess.jar` 中 `CloudClient.getQuotaUsageAndLimit` 调用的 `getTimestampAtMonthStartMidnightInPT`。这是 IDE 的用量估算窗口；官方未承诺服务端在同一秒恢复额度。到时在原 Spark 项目的 Device Manager 顶部 → **Firebase** → 当前项目 核对实际余量，再预约。

**换月后现场核对（北京时间 2026-12-01 16:19）。** 两次打开原项目的 Studio 配置窗口，套餐均为 Spark，已用和剩余分钟均显示 `--`。同一项目的 [Cloud Testing API 配额页](https://console.cloud.google.com/apis/api/testing.googleapis.com/quotas?project=android-vsr-research)中，Spark 的 Android Studio 实体设备串流行显示上限 **30 分钟**、当前用量 **28 分钟（93.33%）**，按页面数字只余 **2 分钟**。[查看当时的配额行截图](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/08a58997ff5e2bd2518e16de133dd781/spark-monthly-quota-20261201.png)。客户端换月不等于后台已补足额度；这些读数也无法区分后台重置与监控数据更新时间。本轮没有预约 Pixel 9a。后续按显示的免费余量决定是否启动原画 → 增强 → 原画三场采集，不用旧用量或 Blaze 行推算。

北京时间 **2026-12-01 17:08、18:19** 两次核对同一 Spark 行，仍显示上限 **30**、已用 **28（93.33%）**。按页面数值余 2 分钟，低于实拍三场采集预留的 5 分钟；本次未预约。

[下载 158 条云机筛选明细（CSV）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/dc9900dc5c068cdc5f4f75d011513979/android-streaming-sr-models.csv) · [查询口径、来源和 SHA-256（JSON）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/064a7d0d6d24abcf752d41aa961eca4b/android-streaming-sr-sources.json)

### Studio 的免费分钟用完后，哪些真机还能测？（2026-12-02）

**Pcloudy 免费试用能连接 Pixel 9 Pro XL / Android 16；这次没有找到原实验的 Pixel 9a / Android 15。** [公开机型页](https://www.pcloudy.com/mobile-app-testing-on-google-pixel-10a/)列有 9a，但新注册的 Free Trial 账号在 Real Devices → All Locations 下搜索 `Pixel 9a` 返回 `No matching devices found`。改搜 `Pixel`，可以选中 Pixel 9 Pro XL 的 Android 14、16 两个条目；本次只连接了 Android 16 的 IND-WEST 真机。该结果只代表检查时的账号库存。

| 这次实际检查了什么 | 结果 |
|---|---|
| 免费分钟和归还 | 启动前手动真机剩 30 分钟，单场最多 30 分钟。归还并刷新 Dashboard 后，手动剩 **28 分钟**、活动连接 **0**。自动化另列 30 分钟、单场最多 10 分钟，不并入手动余额。 |
| 设备和 GMS | 会话网页 ADB 的 `adb shell getprop ro.product.model` → `Pixel 9 Pro XL`；`ro.product.device` → `komodo`；`ro.build.version.sdk` → `36`。`adb shell pm path com.google.android.gms` 返回已安装的 APK 路径。研究 APK 的 beta09 包内含 `pixel 9 pro xl`；均不能代替增强模块的运行回执。 |
| 本机 ADB 与原图 | 免费会话中显示 `More tabs → QConnect → Establish QConnect Tunnel` 和 macOS Apple Silicon CLI 下载入口。[官方操作说明](https://www.pcloudy.com/docs/mobile-app-testing/advanced/qconnect-local-adb-tunnel)要求会话、账号 access key 和临时 IP 放行。第一场只查网页 ADB；第二场用官方 Apple Silicon CLI 和设备端 RSA 授权实测了本机隧道（见下）。 |

**第二场：本机 QConnect 已连通，模块能安装，两次增强请求都在创建会话时回退。** 同一台 `Pixel 9 Pro XL / komodo / API 36`，GMS 版本 `26.45.31`，SDK beta09。模块初查未安装；收到下载完成、安装完成回调后，第 **15.799 秒**由 `isModuleInstalled()` 复核为真。

| 运动片，统一目标为零起算第 24 帧 | 设备回执与原图 |
|---|---|
| 首轮 A → B → A′ | A、A′ 都是原画。B 报设备支持、模块已安装，但 `createSession` 的任务在探针的 10 秒等待窗内超时；另等 2 秒也没有可用会话，实际为 `original_fallback`，增强帧回调 0。三张应用原始 PNG 均经本机 `adb pull` 校验，帧匹配均为 24。 |
| 同一次预约，模块已经就绪后再测 | A 正常；B 再次在同一步超时并回退，增强帧回调 0。A′ 已发起，终态 JSON 的 `adb pull` 失败，这一场未验证。 |

两轮成功取回的 **5 张应用纹理 PNG 字节完全相同**，均为原画。首轮另取回 A、A′ 的释放前系统截图（2992×1344）；B 没有目标增强回调，因此没有选取 B 的系统截图。**这证明免费真机能用官方 ADB 安装 APK、回读私有文件和原始图；没有测到这台手机的超分收益。** `Timed out waiting for Task` 是探针等待超时，不足以判断手机永久不支持、模块损坏或网络异常。下次优先给 `createSession` 的任务与回调各记独立到达时间，区分迟到和未返回，再占用免费的 21 分钟。第二场已归还，刷新后手动真机剩 **21 分钟**，活动连接为 **0**。

**原画第 24 帧（小图预览；两次 B 都回退，未获得增强示例）**

![Pcloudy Pixel 9 Pro XL 原画第 24 帧，缩略图](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/c344a0a1c109769a85feefa594a7428f/pcloudy-first-original.png)

[下载原始纹理、两张系统截图、模块与播放回执、逐帧匹配及 SHA-256 清单（ZIP，5.90 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/c344a0a1c109769a85feefa594a7428f/pcloudy-pixel9proxl-20261202.zip)。五张应用纹理只保存一份相同的原始字节，逐场映射见包内 `index.json`。ZIP SHA-256：`c344a0a1c109769a85feefa594a7428f7965874d507653bfc4b9b8a647ad2549`。素材：Blender Foundation 的《[Tears of Steel](https://mango.blender.org/sharing/)》，[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)。这组是 9 Pro XL 的独立记录，Pixel 9a / API 35 的原定复测仍待同型号。

**会话超时诊断：离线验收（2026-12-02）。** [研究探针与复测命令](https://github.com/AmatsuZero/ondevice-ai-kit/tree/8fcc2cc05f06ec3f6c0d31195d9572e94a2a907e/probes/android-google-sr-readback)分别记录 Task 完成监听器和创建、失败、断开、销毁回调。决策仍为等待 Task 最多 10 秒，再等回调最多 2 秒；若这时超时且无会话，继续播放原画，额外观察不改变选路。时间从调用提交算起，不代表 Google 服务内部耗时。

| API 36 模拟器，受控注入 | 实际观测 |
|---|---|
| 创建回调和 Task 都晚到 | 12.009 秒决定回退；13.506 秒收到创建回调，14.510 秒观察到 Task 成功；25.001 秒结束，仍是原画。 |
| 整个观察窗无创建信号 | 12.014 秒决定回退，到 25.001 秒均未收到，能与上一种情况区分。 |
| 另五种时序 | 及时成功、明确失败（状态 13）、取消、仅 Task 在两次等待之间到达、仅创建回调到达，均按原来的选路规则记录；另核对了断开和销毁回调。 |

未注入的研究 APK 在同一无 GMS 模拟器上完成原画和请求增强两场：分别记录原画、回退；均为未尝试创建会话。模拟器中出现的成功信号只验证探针，未产生 Google 超分画质证据。本轮没有预约云机，Pixel 上两次历史超时的原因仍未确定。下次在模块已就绪的 Pixel 9 Pro XL 先采一场 `--session-timing --modes upscale`，取得实际增强输出后再做画面对照。

[下载七场注入时序、两场正式调试 APK 对照、校验脚本和 SHA-256 清单（ZIP，约 27 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/9c7d5b67d1aa0900b18f20bafdbf009b/android-session-timing-offline-20261202.zip)。

### Pixel 9 Pro XL 真机：25 秒内未收到增强会话信号（2026-12-02）

在 Pcloudy 免费真机 `Pixel 9 Pro XL / komodo / Android 16（API 36）` 上复测一场。Google Play 服务为 `26.45.31`，使用同一版 SDK `16.0.0-beta09` 的研究 APK。模块探针用 **165 ms** 确认模块已安装，播放探针通过 GMS 与设备支持检查，随后用 `960×540`、`SURFACE`、请求超分的配置调用 `createSession`。下列时间从调用提交起算。

| 时间 | 真机回执 |
| --- | --- |
| 10.003 秒 | `Tasks.await` 返回 `TimeoutException`，未取得会话。 |
| 12.005 秒 | 额外等待回调结束，仍无可用会话；播放器选择 `original_fallback`。 |
| 25.000 秒 | 观察结束，未观察到 Task 完成或会话生命周期回调；增强帧回调 **0**。 |

这场复测把判定范围从此前约 12 秒延长到 25 秒。这个观察窗内没有测到延迟返回，超时根因仍未确定。导出的 `1920×1080` PNG 是回退后的应用纹理原画，目标 PTS 为 `1,000,000 μs`；它与前一轮五份已匹配到第 24 帧的 PNG 哈希一致。本场没有增强图、系统合成截图或画质评分。后续优先用本地支持机型或另一家云真机做对照；拿到实际增强帧后再做原画 → 增强 → 原画的同帧比较。

[下载设备与模块回执、播放时序、回退原画 PNG 和 SHA-256 清单（ZIP，约 1.50 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/214e797c07b69ebf5148944190c6c2d2/pcloudy-pixel9proxl-session-timing-20261202.zip)。ZIP SHA-256：`214e797c07b69ebf5148944190c6c2d26c7c626eb5beff9f9b8e73c33a27bf89`。素材同上，为 Blender Foundation 的《Tears of Steel》（CC BY 3.0）。

### 本地 Pixel 9 Pro XL：原画回读通过，增强模块安装报错（2026-12-03）

借到的实体机通过 USB 连接：`Pixel 9 Pro XL / komodo / Android 16（API 36）`，系统构建 `CP1A.260405.005`，Google Play 服务 `26.43.30`。沿用 `16.0.0-beta09` 研究探针和《Tears of Steel》运动片。

| 检查 | 本地实测 |
| --- | --- |
| GMS 与机型 | `SUCCESS`，`isDeviceSupported=true`；查询时增强模块未安装。 |
| 模块安装 | 从发出安装请求到回调 **90.257 秒**，收到 `INSTALL_CALLBACK_ERROR`（`Install failed: INTERNAL_ERROR`）；最终查询仍未安装。 |
| 原画回读 | 单独请求原画，`actual_route=original`，PTS `1,000,000 μs`。USB 回读得到 **1920×1080 RGBA PNG / 1,572,906 字节**；在 72 帧参考中命中零起算第 **24** 帧（`accepted=true, exact=false`）。 |
| 增强效果 | 模块未就绪，本次没有调用 `createSession`，没有增强帧或画质分数。 |

原画 PNG 的 SHA-256 为 `c0b136cb8a688d1d4c5e76e9271c91eb2ec5fcee941f80437191ec2acefaf7aa`，与[前一场云机证据包](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/214e797c07b69ebf5148944190c6c2d2/pcloudy-pixel9proxl-session-timing-20261202.zip)中的 `original-fallback-frame-24.png` 字节完全一致，可下载同一份 PNG 复核。两场卡在不同步骤：云机模块已就绪但会话超时；本地机尚未装好模块。

本地这场未走 VPN。Wi‑Fi 显示 `VALIDATED`，但 ADB shell 对两个 Google Play 域名的 TCP/443 抽测失败，下载域名 `dl.google.com` 可连。这个抽测不能确认 Play 服务的实际下载路径，也不能把 `INTERNAL_ERROR` 归因于网络或 Android 版本。


**同机 VPN 对照。** 装上并连接 VPN 后，Android 显示 VPN `CONNECTED / VALIDATED`，此前未通过的 `play.googleapis.com:443` 与 `play-fe.googleapis.com:443` 在同一手机的 shell 抽测中均通过，`dl.google.com:443` 两场均通过。仍用同一探针和 GMS 版本，安装请求发出后 **1.075 秒**收到同一个 `INTERNAL_ERROR`，复查模块仍未安装；没有调用 `createSession`。这次网络切换改善了抽测连通性，但未解决模块安装，仍无法从回执确定 GMS 的实际下载路径或错误根因。也没有证据表明需要升级 Android。

**同机更新 Play 服务后复测。** Play 商店显示设备已通过 Play 保护机制认证。通过 Play 商店把 Google Play 服务从 `26.43.30` 更新到 `26.45.31`；Android 仍为 16 / API 36，系统构建仍为 `CP1A.260405.005`，VPN 仍是 `CONNECTED / VALIDATED`。同一 beta09 探针依旧得到 GMS `SUCCESS` 和 `isDeviceSupported=true`，但安装请求后 **201 毫秒**再次回调 `INTERNAL_ERROR`（探针启动后 **337 毫秒**复查模块仍未安装）。因此没有调用 `createSession`，也没有增强画面或画质分数。

此前 Pcloudy 上同款 Android 16 Pixel 也用 `26.45.31`，却能装好模块，随后才卡在会话创建。这说明 Play 服务版本号不足以解释两场差异。这三次尝试均在模块安装阶段结束，没有证据支持升级 Android。稍后的只读复查见下文。

[下载无设备序列号和网络配置的三场对照回执（JSON）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/3b5ebb55b9669333042a8b3a377f57b6/local-pixel9proxl-module-network-20261203.json)。时间从各探针的安装请求记到错误回调；回执也列出了探针启动后的终态时间。

**同机只读复查与增强取图（同日 16:41，UTC+8）。** 先前的请求收到了终止报错，期间没观察到下载开始或进度。隔约七分钟，用探针只查询状态、不发起安装，65 毫秒后得到 `isModuleInstalled=true`。因此不能把先前的错误解读成这个模块始终装不上；安装完成的时刻、后台是否续跑以及错误根因均未知。

随后在同机用 beta09 首次实际走增强：提交到收到会话创建回调 **142.85 毫秒**，25 个增强帧回调与提交的源 PTS 一一对应。再以同一运动片做原画 A → 增强 B → 原画 A′，B 的会话创建回调 **73.84 毫秒**，同样记录 25 个匹配回调，无回退。三张 USB 回读均为 1920×1080 RGBA PNG，活动画面 alpha 全为 255，并在 72 张高清参考中命中同一个第 24 帧（PTS `1,000,000 μs`）。两张原画字节相同，两次增强也字节相同；两路互不相同。

应用纹理探索性 PSNR：原画 **23.30 dB**、增强 **34.05 dB**、重复原画 **23.30 dB**。增强 App 仍将这份纹理标作 `candidate_only`；这是单帧证据，不能据此判定系统合成画面、连续播放表现或优于双三次插值。

[下载原画、增强候选 PNG 和同帧复核回执（ZIP，约 4.7 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/d4193fd5177a34d3c483e668ccd96d8e/pixel9proxl-google-vsr-textures-20261203.zip)。

**同机连续播放（2026-12-03）。** 用独立研究探针播放 30 秒的 960×540 / 30 fps 编号片，不开录屏，输出 TextureView 为 1920×1080。原画 A → Google 增强 B → 原画 A′ 各一次；三场均提交 900 帧，无报错或回退。下表取原片时间 `[1, 29)` 秒内的 28 秒，依据 Perfetto 中与该应用窗口关联的实际呈现事件。

| 路线 | SurfaceFlinger 关联呈现 | 间隔 P95 | 间隔 ≥49 ms |
| --- | ---: | ---: | ---: |
| 原画 A | 840（30.00 次/秒） | 33.37 ms | 24 段 |
| Google 增强 B | 840（30.00 次/秒） | 49.98 ms | 118 段 |
| 重复原画 A′ | 840（30.00 次/秒） | 33.35 ms | 11 段 |

三场都没有 ≥55 ms 的间隔。增强场全段收到 898 个可与提交时间匹配的回调；未匹配两帧都在开头（源 PTS 0 和 33,333 μs），中间 28 秒的 840 帧都有匹配回调。三场前后的 Android 热状态均为 0（系统未报告热限制）。因此这一场增强的平均呈现次数与原画相同，但呈现更不均匀。窗口呈现与增强回调分别计数，不能把缺回调直接记为面板丢帧。本次未验证音画同步、长时热稳定性或 CMP Demo。

**预热切换的首帧判定。** 复算上述三场回执，原画 A 与 A′ 各有 897/898 次纹理更新时间戳精确匹配解码器提交的调度时间戳。增强场的 Google 回调参数换回纳秒口径后，按微秒精度匹配 898/898；但该场 896 次 `TextureView` 更新的时间戳与任意解码器调度时间戳均不精确相等（0/896）。此结果只证明这组探针的精确匹配规则不能直接用于 Google 输出纹理；不表示增强丢了 896 帧，也未测出固定时差。双 Surface 实验应分别记录处理回调与目标纹理更新，最终用可读源帧编号验收显示切换，并用独立音频捕获核对是否断音。

[下载三场逐次呈现间隔与回执（ZIP，约 27 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/16cfa441be2510f957d277ac2c5f69a1/pixel9proxl-cadence-20261203.zip)。

直接使用 [Samsung Remote Test Lab](https://developer.samsung.com/remote-test-lab) 走三星账号的免费积分，支持在 macOS 上用 [Remote Debug Bridge](https://developer.samsung.com/remote-test-lab/blog/en/2022/07/13/connect-to-devices-on-remote-test-lab-using-rdb-in-android-studio) 接本机 ADB。先看账号的 [My Credits](https://developer.samsung.com/sdp/blog/en/2023/11/16/testing-watch-faces-in-remote-test-lab-through-watch-face-studio) 和 Galaxy Mobile 空闲列表；若有库存，按上表先找 S25+，其次找 S24。三星账号的实际余额、设备库存及 GMS 模块都尚未确认。若从 Android Studio 的 Android Partner Device Labs 选三星，[默认仍按原串流配额计](https://developer.android.com/studio/run/android-device-streaming)。

**优先补一场 Pcloudy Pixel 9 Pro XL / Android 14（API 34）。** 核对现成的模块、画面两个调试 APK，均为 `minSdk 30 / targetSdk 35`；Google 增强 beta09 的设备列表有 `Pixel 9 Pro XL`。现有 APK 可作为这一场的输入，模块下载与增强会话仍需实测。仅在现有免费余额可确认、当场 QConnect 可用时测试；连上后先核对 `komodo / API 34`，用同一运动片和探针先跑一次增强，记录 GMS 版本、模块状态、会话结果及原始 PNG 回执。Android 14 与 Android 16 的对照可能同时受系统、GMS 及云机分配影响，不能单凭一场把差异归因给 Android 版本。

| 可选渠道 | 免费条件及能回答的问题 |
|---|---|
| BrowserStack App Live | [免费试用](https://www.browserstack.com/support/faq/plans-pricing/plans/what-do-i-get-with-a-free-trial)标明合计 30 分钟、每台可用设备 1 分钟；[文件下载](https://www.browserstack.com/docs/app-live/media/download-files)限 Team Pro / Enterprise Pro，未确认试用能取回探针生成的原始 PNG。 |
| Sauce Labs | [Virtual USB](https://docs.saucelabs.com/mobile-apps/features/virtual-usb/)须企业套餐的专用设备；[Real Device Access API](https://docs.saucelabs.com/mobile-apps/real-device-access-api/real-device-access-api-introduction/)也需企业授权。普通试用不能当作可直接复用现有 ADB 采集的备选。 |
| AWS Device Farm | [官方报价](https://aws.amazon.com/device-farm/pricing/)列出限时的一次性 1,000 设备分钟，用完按 0.17 美元/分钟。[Device Connect](https://docs.aws.amazon.com/devicefarm/latest/developerguide/device-connect-support.html) 支持本地 ADB，只适用于按量计费的公开 Android 真机。先确认账号有足够可用试用分钟，再查远程会话是否实际有 Pixel 9a / API 35；未确认余额或机型不预约。 |
| Firebase Test Lab 批量测试 | [配额页](https://firebase.google.com/docs/test-lab/usage-quotas-pricing)将 Spark 每天至多 5 次实体机测试与每月 30 分钟串流分列，但[控制台入门](https://firebase.google.com/docs/test-lab/android/firebase-console)要求 Blaze。原项目无账单能否提交尚未验证。批量测试还需测试 APK，在设备端编排三场并导出原始 PNG 和回执；不能直接运行现有主机采集脚本。新平台 [Device Run 有 tegu-35 实体机](https://docs.cloud.google.com/developer-device-platform/device-run/android-instrument)，但[要求项目启用结算](https://firebase.google.com/docs/test-lab/migrate-faq)。 |
| 华为 AppGallery Connect 云调试 | 用于单独验证 **HMS AV Pipeline**。[官方 FAQ](https://developer.huawei.com/consumer/en/doc/appgallery-connect-guides/agc-clouddebug-faq-0000001058073610/)说明实名认证后有 24 小时免费时长，剩余少于 2 小时可申请延长；[设备申请说明](https://developer.huawei.com/consumer/en/doc/appgallery-connect-Guides/agc-clouddebug-debugequip-0000001122212029/)明确提供实体机。[HMS Toolkit 文档](https://developer.huawei.com/consumer/en/doc/tools-guides/cloud-debugging-0000001051084360/)限定其云调试入口在欧洲和俄罗斯可用。先核实已有账号入口、可安装 Android APK 的系统及适配芯片；不能用这一渠道的华为结果替代 Google Pixel 验收。 |

换机后先检查实际型号、系统、GMS 与模块状态，再验证研究 APK 的私有回执和原始 PNG 能通过 ADB 取回。现有采集器的真机检查严格限定 Pixel 9a / API 35；其他机型需单独增加并验证设备检查。只有在同一台设备、同一素材上依次取得原画 A、实际增强 B、重复原画 A′，且释放前截图内容命中同一源帧，才评价这台设备的增强画质。远程网页预览仅供操作。其他平台的账号库存及试用条件仍以实际登录结果为准。

## 模拟器回退原画时，声音停了多久

在没有 Google Play 服务的 Android 16（API 36）模拟器上，同一 APK 播放一段带连续 440 Hz 测试音的 30 秒视频，约第 3 秒暂停并重建播放器。**即使直接恢复原画，也有 620、710 ms 的低电平；先尝试 Google 增强、报错后再恢复原画，两场分别为 910、870 ms。** 四场都播到了片尾。这说明当前探针能恢复播放，但这条重建路径会打断音频；不能用它估算产品无取证暂停时的断音，也不能推算真机增强耗时。

| 场次（执行顺序） | 恢复路径 | 应用暂停至请求播放 | 录音中切换低电平 | 第二次只暂停取图的低电平 |
| --- | --- | ---: | ---: | ---: |
| 1 | 直接原画 | 658 ms | 620 ms | 130 ms |
| 2 | 增强失败 → 原画 | 930 ms | 910 ms | 160 ms |
| 3 | 增强失败 → 原画 | 875 ms | 870 ms | 150 ms |
| 4 | 直接原画 | 739 ms | 710 ms | 160 ms |

**怎么量的。** 用 Emulator 控制台的 `screenrecord` 录制模拟器输出，解码 WebM 内的 Vorbis 音轨为单声道 44.1 kHz PCM。以每场 10 ms 窗的 RMS 中位数为基线：低于 5% 且连续至少 50 ms 算一段低电平。在起音后 2.5–4.8 秒内寻找开始的最长低电平。源音轨的全部 10/20 ms 窗都高于自身基线的 10%；四场恢复后的 10–25 秒区段均未再检出 ≥50 ms 的低电平。改用 20 ms 窗及 2% / 10% 阈值复算，四场的切换时长分别落在 600–620、900–920、860–870、700–720 ms。

**测量边界。** Media3 1.12.0-rc01 研究 APK 在切换前和新播放器首帧之后，各故意等待 150 ms 再截图；第二次暂停只取图，没有重建。两场尝试增强均报 `ERROR_CODE_VIDEO_FRAME_PROCESSING_FAILED`，各回退一次。表中时长按录音样本数计算，没有在容器时间戳间隙补零；按切换低电平两端的容器时间戳计算，四场分别约 619、901、876、692 ms。音轨为等频纯音，无法据此判定声音相对画面提前或落后，也无法识别是否重播了某一段。下轮真机应去掉取证用的暂停，并使用可定位的声音与画面标记。

[下载四场测量 CSV](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/159b471483a63c2ddcde9a12e14c71cf/media3-switch-audio.csv) · [下载四段 7.5 秒合成音频、逐 10 ms 数据与源音轨校验（ZIP，约 345 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/bda4c0c130e4f9eeceefe554e1514fb0/media3-switch-audio-windows.zip)。压缩包中的 FLAC 保留录屏解码后的电平，未放大音量。研究 APK SHA-256：`555619dbeabf5afb4448b669cdcd9a68bb363254abbcf5ac4a664955430acf04`。

### 播放器重建前后，录屏里的声音与画面相差多少

**这六场无 GMS 模拟器实验没有显示：尝试增强失败后回退，会让声音比直接重建原画多出一个固定的延迟。** 两条路径的录屏里都是先出现亮块、再听到对应短音，而且播放器还没重建时就已存在偏移。上一节的断音时长与这里的声画偏移是两个不同指标。

同一个 Media3 研究 APK 播放一段 30 秒合成片，13 个亮块各配一个不同频率的短音；源文件实测声画标记相差 0–0.67 ms。在独立的 Android 16 无 GMS 模拟器上交错跑了三场直接重建、三场尝试增强。六场均播至片尾；三次增强请求均报 `ERROR_CODE_VIDEO_FRAME_PROCESSING_FAILED`，各回退一次。下表是**模拟器录屏中声音起点减去画面 PTS**，单位为 ms，正值表示录到的声音较晚。为避免缺帧影响比较，每列在六场中都使用相同的源帧号。

| 实际场次 | 重建前：帧 29 | 重建后第一个标记：帧 96 | 第二次取图恢复后：五个共同标记的中位数 |
|---|---:|---:|---:|
| 1 · 直接原画 | +94 | +89 | +95 |
| 2 · 尝试增强后回退 | +128 | +103 | +159 |
| 3 · 尝试增强后回退 | +192 | +159 | +184 |
| 4 · 直接原画 | +157 | +181 | +187 |
| 5 · 直接原画 | +130 | +119 | +162 |
| 6 · 尝试增强后回退 | +197 | +162 | +182 |

**怎样解读。** 六场共 78 个声音标记全部识别；其中 69 个在对应亮块首帧就读到准确编号，另 9 个首次读到的是后续帧，未计偏移。末列固定用 226、549、628、714、789 五帧。相对各场自己的第 29 帧，直接重建的末段变化分别为 +1、+30、+32 ms，失败回退为 +32、−8、−15 ms。这些数据没有分离播放器、虚拟音频和录屏时钟；不能据此给播放器加固定音频补偿，也不能推断成功增强时手机扬声器与面板是否同步。

**如何复核。** 每个亮块用画面内的编号和反码核对，每个音用频率识别，两个声道混为单声道后按原音频包的时间戳定位。另取一场旧的原画对照，单独推迟录音轨 120 ms，13 项结果均相应增加 120 ms。新六场的 69 项有效配对用另一种起音算法复算，最大差约 1 ms。一次在源片 95 ms 即停止的启动预检未计入六场。真机验收应在成功增强的同一部手机上加原画对照，区分录屏音轨与扬声器、屏幕的实际输出。

[下载逐标记 CSV（含未计分项及单列旧对照）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/8cf069cf36965d8256bce05524dc24a6/virtual-av-pairs.csv) · [下载复核包：虚拟音轨、时间戳、画面编号采样、同帧对照及复算脚本（约 281 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/efe135a1fcd1445c2756c050090c4f27/media3-marked-output-evidence.zip)。解压后运行 `python3 verify.py`（需 FFmpeg）；六场新数据与旧对照分别统计。

## 独立 Google 实验播放器：增强不可用时，原画是否接着播？

**实测：接着播。** 2026-12-01，在没有安装 Google Play services 的 Android 16（API 36）模拟器上，独立播放器先用实际的 `CodecPlayer` 播放 960×540、30 fps 的 H.264/AAC、BT.709 SDR 编号片。点击“尝试 Google”，系统可用性接口返回 `9 / SERVICE_INVALID`；没有创建增强会话。点击前两张系统截图解出第 **75、97** 帧，点击后解出第 **122、160** 帧。按系统 UI 树给出的同一视频区域裁切，每个读数均通过同步码和反码检查。这证明观察点上的原画向前播放；未测点击瞬间有无掉帧或音频间断。

![模拟器系统截图，左为请求前第 97 帧，右为服务不可用后第 122 帧](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/c2c12fb89879dd864e26a7c661c1c0a9/google-player-original-fallback.png)

**解码器已经切换后才失败怎么办？** 以下是同一模拟器上单独测试包的故障注入。测试会话把原画显示 Surface 直接交给实际的 Android 解码器，没有执行 Google 增强。

| 注入时机 | 检查到的结果 |
| --- | --- |
| 模块未就绪，尚未交接解码器 | 返回原画；仍是同一实例，没有重开。 |
| 已连接并播放，重复送达错误 | 0.950666 秒发起交接，2.206666 秒触发错误；新原画解码器的实际 seek 目标为 **2.206666 秒**，随后进度到 2.694666 秒。重复错误没有第二次重开。 |
| 暂停时已交接、尚未收到格式回调，主动触发超时处理 | 原画 seek 回 **2.694666 秒**，在 400 ms 检查窗口内保持暂停，测试会话仅释放一次。 |
| Activity 已关闭，旧回调及重复会话迟到 | 状态保持关闭；重复交付的同一迟到会话只释放一次。已连接时收到处理回调也不会显示“可见增强已验证”。 |

**同一实验包在 TECNO KM9 真机上。** 2026-12-01，Android 15 / API 35，Google Play services 25.10.36。可用性探针通过本机 GMS 检查，随后设备支持查询返回 `UNSUPPORTED`，未进入模块检查、下载或增强会话。该 beta09 在本地匹配设备型号；系统当时有 VPN 网络，未设置全局 HTTP 代理，这不会改变型号判断。本次没有测试该应用访问 Google 下载服务器的连通性。[下载真机原始探针回执](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/90539fc9811b8a9aedd11cc836545ad7/tecno-km9-player-probe.json)。

**这台真机拒绝增强后，播放和暂停是否都保持？** 用同一实验包和编号片，直接从播放器选片并点击按钮，没有注入故障。播放中点击“尝试 Google”，系统合成截图在点击前解出第 **86、117** 帧，提示设备不支持后解出第 **156、203** 帧。另一次先暂停再点增强：点击前后及稍后均为第 **103** 帧，三张视频区域的 RGB 像素完全一致；手动点“播放”后读到第 **139** 帧。失败没有让正在播放的视频从头重播，也没有把已暂停的视频自动播起来。暂停时提示仍写“原画继续播放”，这句文案和实际状态不符。未测音频中断、连续掉帧或增强画质。

![TECNO KM9 实测：播放中请求前后、暂停中请求后以及手动恢复后的画面](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/1df519c9fdc657a82a5235b01b04a87f/km9-playback-samples.png)

该 ROM 的无障碍树把视频节点显示为普通 View；用 Activity 原生视图树交叉确认 SurfaceView 的固定范围后裁图，没有调整取景寻找帧号。[下载八张真机视频区域截图、状态文字和复核脚本（ZIP，约 1.32 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/10e0f54c24d62016e24a80e3ec6f7cba/km9-player-fallback.zip)。解压后运行 `python3 verify.py`（需要 Pillow），可复算帧号和暂停画面的像素散列。

**怎么运行。** 使用[固定提交的独立示例](https://github.com/AmatsuZero/ondevice-ai-kit/tree/5f268630101f9dc30d1ea23b9658ef36543ff444/examples/android-realtime-sr)，在仓库根运行 `./gradlew -PenableRealtimeSrDemo=true -PenableGoogleSr=true :examples:android-realtime-sr:assembleDebug`。实验包 ID 为 `io.ondeviceai.realtimesr.demo.google`；从系统选片器选择上面的输入规格，然后点击“尝试 Google”。普通包仍是 API 26 起，实验包是 API 30 起。两包分别通过 45、49 个 JVM 测试及 lint；普通包 SHA-256 与改动前逐字节一致。正式 SDK 和 CMP 默认播放器未改动。

[下载四张原始截图、帧号复核脚本、测试包源码及验收记录（ZIP，约 1.10 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/736ff6b19b3bbe224ac12d5866bcbaad/google-player-fallback-evidence.zip)。解压后运行 `python3 verify_capture.py`（需要 Pillow）。实验包 SHA-256：`5b517ca710715c235f34b5fc5789775fa6deaf4fcec2363721c384c7e6fcfbe2`。下一步是在支持的 Pixel 上用**这个播放器**实测真实会话输出，并比较同一素材、同一帧的原画和增强画面；这里只证明拒绝增强和恢复原画的行为。

### 预约 Pixel 前：哪些实拍片能直接导入？

2026-12-01，用本地 API 37 模拟器的 Android `MediaExtractor` 读取了上文两份《Tears of Steel》运动片段，对照独立播放器实际的输入检查。两份都是 960×540、H.264、24 fps、72 帧（3 秒）；**两份都未通过输入检查**。在这台模拟器上，只给探针原片补一轨 AAC 静音仍然不够。

| 输入（同一场景） | AAC | Android 读到的色彩标准 / 传递特性 | 能否进入增强尝试 |
| --- | --- | --- | --- |
| 上文「运动实拍输入」原件（SHA-256 前缀 `6ae73ca8`） | 无 | 71 / 未提供 | 否 |
| 原件复制视频轨、仅加 AAC 静音 | 有 | 71 / 未提供 | 否 |
| 上文荣耀表内的「540p AVC MP4」（`4255e05c`） | 有 | 未提供 / 未提供 | 否 |

播放器要求 Android 返回 **1 / 3**（BT.709 / SDR Video）。主机在两份原件中都读到了 BT.709 矩阵，但这不等于原色和传递特性齐全；原件制作记录也明确写着原素材未指定色彩标签。保留它们用于已有的探针和主机画质对照。下次为**独立播放器**预约前，先用色彩来源明确且带 AAC 的实拍片验证输入，再在 Pixel 做同文件、同帧的原画→增强→原画对照。本项没有调用 Google 增强，也没有使用云真机分钟。

### 已通过播放器输入检查的实拍片：戈达德园区航拍

**实拍输入 MP4 · 960×540、2.4024 秒、72 帧。** [打开或下载录像（280 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/76fd2872971f138c8323eccfe6a60258/goddard-540p.mp4)。素材：NASA/Francis Reddy，[NASA Goddard Space Flight Center · Building 21 Corner Sunset 原始航拍](https://svs.gsfc.nasa.gov/14483/)。从 1080p 原片保留前 72 帧，按面积缩小后编码为 H.264，添加 AAC 静音；源视频原色、传递特性和矩阵均明确为 BT.709。帧率 30000/1001；不用于测音画同步。

**实际播放器通过了哪一关？** 在 API 37 模拟器上，Android 读到 BT.709/SDR（1/3）及 AAC；从系统选片器打开后，独立播放器显示原画，“尝试 Google”按钮可用，短片播到结束。下图是来自视频视图的两次截图。这次没有启动增强会话。

[![模拟器原画播放：两次视频区域截图](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/ce1a4cca6a8ab6ea549e11a2e3efa810/goddard-playback.jpg)](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/ce1a4cca6a8ab6ea549e11a2e3efa810/goddard-playback.jpg)

**上真机前锁定的画质对照帧：第 24、49 帧**（从 0 起，分别约 0.801 秒、1.635 秒）。在同一主机把 540p 双三次放大到 1080p，与原片中央 1920×800 区域的同帧比较，灰度 PSNR 分别为 **34.21、34.23 dB**。这只是插值基线。三个镜头各测前 72 帧，同一匹配门槛下这段有 7 帧可用，另两段分别为 1 和 6 帧。此片的第 48 帧在主机对照中更像第 49 帧，未计分；不因画面相似而放宽门槛。

**评分负对照。** 把第 24 帧当第 49 帧，或清空第 24 帧的 alpha 而保留正确的 RGB，都不得产生 PSNR。单独运行历史帧匹配脚本会忽略 alpha，给后一张透明图打出 34.21 dB；复核入口先检查图像完全不透明，再做内容匹配，两项都已拒绝。[下载离线复核包（含 540p 片、1080p 参考、两次截图、72 帧筛查、脚本及四组校验，约 5.3 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/ffe5bfea1836bbb02b4b4b70694fae46/goddard-player-evidence.zip)。解压后运行 `python3 verify.py`（需 FFmpeg、ffprobe 和 Pillow）。上 Pixel 后沿用同一 MP4、同一目标帧和门槛；未取得有效增强画面就不报告增强分数。

**读图脚本复核。** 上述 ZIP 保留历史脚本；ZIP 的 `verify.py` 会先拒绝透明图。研究分支的[现行帧匹配脚本与回归测试](https://github.com/AmatsuZero/ondevice-ai-kit/tree/76deaed578df9cb57852cd5f22141e9d5eaa6fe2/probes/android-google-sr-readback/scripts)（`76deaed`）已把 alpha 检查放进匹配器本身。本轮直接用已发布 ZIP 的原始图片重跑：第 24、49 帧分别为 **34.2069、34.2333 dB**；错帧及保留正确 RGB 的全透明图都被拒绝且不输出 PSNR。

### 96 秒循环片：只用于会话切换预检

[下载 960×540 长片（MP4，11.4 MB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/531c1ebb20fb1afa1d29cc26b5432fe3/goddard-540p-seamless40.mp4)。它把上面的 **72 帧实拍输入无重编码重复 40 次**，另配 AAC 静音；共 2,880 帧、96.096 秒，SHA-256 为 `531c1ebb20fb1afa1d29cc26b5432fe3595771e7f4aa3b693af342da0a98db4c`。逐帧解码内容与原 72 帧循环一致，显示时间戳间隔为 33.366–33.367 ms。它给会话切换留出时间，**不能**用于评价自然运动节奏、温升，或凭重复画面唯一定位某一轮的帧。最终同帧画质对照仍用上方原始短片。

在本地 API 37 `Medium_Phone` 模拟器（型号 `sdk_gphone16k_arm64`）预检：**GMS 存在**，输入可打开且“尝试 Google”按钮可用；点击后应用提示“设备不支持 Google 视频增强；原画继续播放”。三张原始截图的视频 Surface 区域有变化，但增强未激活，故这里只记录不支持后的播放路径，不计任何增强画质或性能分数。

[查看请求后原始截图](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/aa5f8a788ea4b8fcbed82edd12f800b0/loop-valid-after.png) · [下载三张截图、模拟器状态及循环片制作回执（ZIP，约 2.16 MB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/2b2a341ac411bbe0b7edf79a024d930e/goddard-loop-preflight-20261201.zip)。下一次在支持机型上先核实际型号、模块和长片的播放路径，再以短片采集原画 A → Google 增强 B → 原画 A′；只有 B 有可见且同帧的有效画面，才进入评分。

### 本地 Pixel 9 Pro XL：播放器切换时输出 Surface 已被占用（2026-12-03）

在同台已通过研究探针的 Pixel 上，用独立 debug 实验播放器（`b0981c6`）播放 96 秒测试片。原画可见，输入检查通过；点击「尝试 Google」后收到 `Failed to initialize session resources.`，界面回到原画、增强回调为 0。回退后连续四张系统截图的同一视频区域均有内容变化，证明回退原画在观测点上继续播放。未测切换瞬间停顿或音频。

同一时间窗内，Android 对 `GooglePlaybackActivity` 的输出 Surface 记录 `BufferQueueProducer: connect: already connected (cur=3 req=1)`，同时出现 `EGL_BAD_ALLOC`。当前播放器先调用 `setOutputSurface`，后释放原画解码器，解释了两路争用同一个显示 Surface。立即用同机同版 SDK 的研究探针复核，仍能走增强、收到 22 帧回调并由 USB 取回 PNG。该对照用另一段输入，证实设备增强仍可用；不能算成此次播放器切换成功。

修复验证点：先完成原画解码器对输出 Surface 的释放，再让 Google 接管；若接管失败，按保存的位置和播放状态只重开一次原画。需要在独立播放器证明该切换和失败回退，再验证 CMP 宿主；本轮未改播放器、CMP 或 SDK 代码。

[下载系统截图裁出的原画/回退视频区域与脱敏回执（ZIP，约 4.3 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/95847ccbbce788b73bac1b3ad25b4957/local-pixel9proxl-player-handoff-20261203.zip)。

### 本地 Pixel 9 Pro XL：独立播放器双向切换通过（2026-12-03）

用同一台 Pixel 9 Pro XL（Android 16 API 36、GMS 26.45.31）与同一段 96 秒 Goddard 长片，独立实验播放器 [`180c476`](https://github.com/AmatsuZero/ondevice-ai-kit/commit/180c47678f7d8796d0be5faa23fd27b5da3815d5) 完成 **原画 → Google → 手动切回原画**。Google 路径的两次观察相隔 29.2 秒，处理回调从 **120 到 960**；切换前、Google 路径和切回后的三组系统截图分别在同一视频区域内观察到画面变化。构建、Lint 和 **53 项 JVM 单测**通过。

![Pixel 9 Pro XL 视频区域：原画、Google、切回原画](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/86c187dd9bf49af3d00bc0746353f077/local-pixel9proxl-player-roundtrip-20261203.jpg)

原画解码器在后台释放完成后才让 Google 接管，放弃切换时过期回调不能再绑定。只修释放顺序的 SurfaceView 场次收到 71 次回调后报 EGL swap 失败。换成 TextureView 后、仍传入实时调度时间戳的场次收到 239 次回调后报 `Packet timestamp mismatch`。通过版使用 TextureView 并把视频自身的 PTS 传给 Google，仍用音频时钟控制送帧节奏。两次失败均自动回原画。

[下载六张视频区域原始裁图、APK/片源哈希和脱敏验证回执（ZIP，约 4.8 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/80779b306be892560450039683eb2dad/local-pixel9proxl-player-roundtrip-20261203.zip)。截图是功能证据，未对齐源帧，不用于计算增强画质；未测切换瞬间停顿、丢帧或音频间断。通过范围仅为独立实验包，CMP 播放页和 SDK 未接入这条路径。

### 本地 Pixel 9 Pro XL：切换停帧与音频间隔（2026-12-03）

**双向切换仍有明显停顿，不宜直接作为 CMP 播放页的默认切换。** 同台 Pixel 9 Pro XL（Android 16、GMS 26.45.31），复用独立实验包（提交 180c476）。输入改为 960×540 / 30 fps / 30 秒合成编号片，加连续 440 Hz AAC；输入 900 个编号全部按序读回。用 scrcpy 只录应用的视频矩形，并通过 Android 播放捕获复制内部音频；没有开麦克风。三场测量前后 Android thermal status 都为 0。另有一场被附近设备提示打断，剔除。

| 场次 | 切入 Google：画面未换帧 | 切入 Google：测试音低电平 | 切回原画：画面未换帧 | 切回原画：测试音低电平 |
| --- | ---: | ---: | ---: | ---: |
| 一直播原画（对应两个时间窗） | 65 ms | 未检出 | 57 ms | 未检出 |
| 双向切换 1 | 2,889 ms | 250 ms | 1,239 ms | 400 ms |
| 双向切换 2 | 3,085 ms | 270 ms | 1,180 ms | 400 ms |

**测量口径。** 画面取切换附近录制中两个不同有效源帧编号之间的最长间隔；两场各有 51–109 个中间采样仍是同一旧帧（四段分别为 86、53、109、51），不是录制整段缺样。切回时第一张新编号较旧编号回退 1–2 帧；没有量长期声画同步。音频按 10 ms 窗测量 440 Hz 分量，连续至少 50 ms 低于该场中位幅度 20 dB 算一段。第一次切回的 400 ms 中与一个 10 ms 音频包时间缺口重叠；第二次切回复现 400 ms，同窗未见该缺口。录制时钟用于计算长度，ADB 点击标记只用于定位附近窗口。此结果含录制开销，不是面板扫描、扬声器听感或增强画质结论。

![同一台 Pixel 上的画面间隔与测试音衰减](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/74299132b50390dbfe784c888b069731/pixel9proxl-google-switch-timing-20261203.png)

[下载三场逐帧编号、音频电平、测试片与复测脚本（ZIP，约 3.4 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/8f0cb1b4af00c271289221005069472d/pixel9proxl-google-switch-timing-20261203.zip)。切换分段结果见下一小节。

### 本地 Pixel 9 Pro XL：切换停顿发生在哪一段（2026-12-03）

同一台真机、同一独立 APK（提交 `180c476`），再做四场「原画 → Google → 原画」。两场用原编号片（8.333 秒一个关键帧）；两场把同样的 900 个编号画面重编码为 0.5 秒一个关键帧，AAC 轨直接复制。四场都观察到 Google 回调并手动切回，测量前后 Android thermal status 均为 0。

| 编号片 / 场次 | 切入 Google：画面停顿 | 切回原画：画面停顿 | 切入：测试音低电平 | 切回：测试音低电平 |
| --- | ---: | ---: | ---: | ---: |
| 8.333 秒 / 1 | 2,927 ms | 1,112 ms | 270 ms | 370 ms |
| 8.333 秒 / 2 | 2,983 ms | 1,333 ms | 310 ms | 400 ms |
| 0.5 秒 / 3 | 2,986 ms | 400 ms | 270 ms | 420 ms |
| 0.5 秒 / 4 | 2,961 ms | 362 ms | 290 ms | 360 ms |

**切入 Google。** 旧 AVC 输出 Surface 断开后，约 104–127 ms 内就出现新 AAC 解码器输出缓冲就绪日志（新 AVC 的对应日志更早）。随后约 2.20 秒才出现 Google `TfLiteGpuDelegate_New` 日志，再过 609–650 ms 录屏才读到一个不同的源帧编号。四场的 Google 图加载日志到 GPU delegate 日志均约 2.4 秒；缩短关键帧间距没有减少这段约 3 秒的画面停顿。下一步优先验证能否让 Google 在独立输出 Surface 上预热，等新画面真正可用再移交显示。

**切回原画。** 长关键帧间隔下，新 AAC 输出缓冲日志至换帧还等 915–1,160 ms；短间隔下只等 181–195 ms。实验播放器每次重开会从前一个关键帧开始解码并丢弃目标位置之前的视频帧，结果支持这段追帧工作是切回停顿的重要来源。短间隔版本也重编码了视频，两组各两场，不能把差值全部归给关键帧间距。音频低电平未随画面同步缩短；另一个验证方向是切路由时保留 AAC 解码、AudioTrack 和时钟。

**测量口径。** 用两条手机端 monotonic 日志夹住每次 ADB 点击；保留 scrcpy 编码器原始设备 PTS，与录制容器逐包回验（差异 ≤0.51 ms 是容器时间量化误差）。画面停顿从录到旧编号至下一个不同编号，期间持续录到旧帧。缓冲与 GPU delegate 日志是阶段标记；未直接记录 Google 第一次帧回调、视频解码的第一个合格帧或物理屏幕显示时刻。音频取数字播放捕获中的 440 Hz 分量，部分低电平区间与 3–10 ms 包间隔重叠。本轮不评价同帧画质。

[下载分段时间线、四场逐帧编号与音频电平、独立复算脚本（ZIP，约 108 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/5d11b4bfc9ec2a727c52f9584583ef9c/pixel9proxl-google-switch-stages-20261203.zip)。

### 本地 Pixel：双 Surface 并跑预检（2026-12-03）

同一台 Pixel 9 Pro XL 上，把原画探针放在物理屏，Google 增强探针放在临时显示。两路各用一个硬件 H.264 解码实例（均为 `c2.exynos.h264.decoder`），各解出 900 帧。原画纹理、Google 纹理和 Google 处理回调同时更新 **24.87 秒**，其中 24 个完整的一秒区间都观察到三路事件，Android thermal status 前后都是 0。临时显示的 10 fps 录制前缀可按序辨认 270 个 Google 输出帧编号；录制器退出超时，结尾未完整写入，随后确认临时显示已撤除。本场有额外录制编码器，双探针均未播放音频，结论限于两路并行和实际可见的 Google 画面。

切换对照换用同一个 30 秒编号片（同一 AVC 码流，增加 440 Hz 和每两秒一个音频标记），沿用会重开音视频的独立播放器 `180c476`。两次切入最长换帧间隔分别为 **3,175 / 2,951 ms**，数字音频低电平 **350 / 290 ms**；切回分别为 **1,121 / 1,183 ms**，音频低电平 **420 / 380 ms**。第一轮切回编号从 423 退回到 421。接下来用同片比较保留原画和原音频的独立播放器预热路径；当前数据还不能判断同播放器切换是否连续。

[下载双路计数、两轮逐帧编号、数字音频标记和测量回执（ZIP）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/da27e8f7b79d6be363cc222d6af57006/pixel9proxl-dual-surface-preflight-20261203.zip)。录制只反映捕获的画面和内部数字音频；不推导面板或扬声器时序。

### 双 Surface 预热：模拟器验收（2026-12-03）

[独立 debug 播放器实验 `e4cbe59`](https://github.com/AmatsuZero/ondevice-ai-kit/commit/e4cbe59b52b7e5bb97c4b416c065432bda6e9cbe)新增「预热切入」。原播放器继续输出画面，保留 AAC 解码、AudioTrack 和音频时钟；第二路只解码 AVC 给 Google。匹配到本次请求的送帧回调，并观察到随后更新且有内容的 Google 纹理，才交换两个预览的位置和大小；切回时直接恢复仍在运行的原画。此处的回调和纹理检查只决定能否尝试切入，不证明显示了同一源帧。

- **原画回退（API 37 模拟器）**：点击前读到 61、84 帧，点击预热后读到 96 帧，提示设备不支持 Google 增强后仍读到 158、181 帧，且可再次尝试。截图只能证明这些采样点的原画继续更新。
- **切换布局（模拟器注入显示决定）**：切入时两个实际 TextureView 保留原有纹理，切回时原画纹理、原播放器和 AudioTrack 仍是原实例，原画时钟继续前进。这项测试未调用 Google，也未采集音频波形。
- **构建检查**：debug APK、56 项单测和 Lint 通过（0 错误、9 警告）。实验独立于 CMP Demo 和 SDK。

[下载模拟器截图、帧号、构建回执和复测脚本（ZIP，约 1.2 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/66747a24700f83129c61f67badb879c4/emulator-prewarm-validation-20261203.zip)。等 Pixel 9 Pro XL 可用后，用上面的同一带编号和音频标记片，实测切入和切回至少两场，并测取消和失败回退。目标是切换附近最长换帧间隔 ≤100 ms、编号不倒退，且数字 440 Hz 无连续 ≥50 ms 的低电平。点击到首张有效增强画面、切换停顿和音画偏移分开报告。

### 双 Surface 预热：真机切换（2026-12-07）

同一台 Pixel 9 Pro XL（Android 16 / API 36）、同一个 30 秒编号和音频标记片，先跑模拟器验收过的 `e4cbe59`，再只改显示布局复测 [`f581c05`](https://github.com/AmatsuZero/ondevice-ai-kit/commit/f581c053e9554fd37c0f1630735b417759e6c95c)。三次旧布局切入各录到 **2–4 张短暂拉伸的画面**，彩条仍在，顶部帧号被裁掉；因此 101–114 ms 是两个不同**可读**编号之间的间隔，不能当成整段画面冻结。修正后，两个 TextureView 在挂载时就是全尺寸，预热小窗只等比缩放和平移，切换时不改实际尺寸。

| 版本 / 场次 | 点击至应用切入决定 | 切入最长可读帧间隔 | 切回最长可读帧间隔 | 切入窗口不可读样本 |
| --- | ---: | ---: | ---: | ---: |
| 始终原画（同场两个时间窗） | — | 66.23 ms | 62.50 ms | 0 |
| 旧布局 1 | 4.263 s | 101.00 ms | 99.50 ms | 4 |
| 旧布局 2 | 3.486 s | 114.46 ms | 57.07 ms | 3 |
| 旧布局 3（取消后重试） | 3.709 s | 111.64 ms | 58.79 ms | 2 |
| 固定尺寸 1 | 3.540 s | 83.27 ms | 57.32 ms | 0 |
| 固定尺寸 2 | 3.554 s | 97.26 ms | 83.40 ms | 0 |
| 固定尺寸 3（取消后重试） | 3.615 s | 64.08 ms | 51.44 ms | 0 |

固定尺寸的三场都满足本轮 **≤100 ms** 目标，切换窗口中没读到倒帧，也没有连续 ≥50 ms 的 440 Hz 数字音低电平。等待增强的约 3.5–3.6 秒内，录屏原画编号继续前进；应用决定后首次读到新编号的总耗时约为点击后 3.60–3.62 秒。取消的第一个请求未切入，第二个请求切入并正常切回。另外在真机取得真实增强后，用测试入口注入失败：原画恢复全尺寸，原播放器、音轨、纹理及播放时钟都保留。故障由测试注入。

**测量口径。** 比对录屏原始设备 PTS 与容器逐包时间戳，最大差 0.50 ms；七场首尾 thermal status 都是 0。切入窗口从点击前 150 ms 到应用切入决定后 550 ms；回原画从点击前 150 ms 到点击结束后 550 ms。取不同可读编号之间的最长间隔；测试音按 10 ms 窗判断是否低于该场中位幅度 20 dB。用严格相邻编号匹配可读音频标记时，录屏内视频减数字音频的偏移中位数：原画对照 −140 ms，固定尺寸三场分别 −147、−136、−149 ms。这个偏移也存在于原画对照，含采集路径，不解读为面板／扬声器时差。实拍画质、长时间性能和多机型覆盖仍未由本轮验证；正式 CMP Demo 和 SDK 未改动。

**切入画面对照（1/4 倍速，无音轨）：左为旧尺寸切换，右为固定尺寸。** [打开或下载 MP4](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/ae981110297b0afed99327d39e78d10d/pixel-prewarm-geometry-comparison-20261207.mp4)。

[下载七场逐帧编号、数字音频频带、测试片、截图和复算脚本（ZIP，约 4.6 MiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/c99fd60a5efe3dce33d1ac2b3637b22e/pixel-prewarm-handoff-evidence-20261207.zip)。解压后运行 `python3 verify-export.py` 可复算表内间隔、不可读帧、倒帧和 440 Hz 低电平。

### Pixel 9 Pro XL：实拍画质与持续预览抽测（2026-12-07）

同一台 Pixel 9 Pro XL，Android 16 / API 36（`CP1A.260405.005`）、Google Play 服务 `26.45.31`，使用独立播放器 `f581c05` 的双 Surface 预热路径，播放器一直保留原画解码和音频。素材仍为 NASA/Francis Reddy 的戈达德园区航拍。正式 CMP Demo 和 SDK 未改动。

**持续预览。** 540p、30000/1001 fps，源片前 72 帧无重编码循环 120 次（288.288 秒，AAC 静音）。先播原画，再预热切入，应用记录从切入决定到手动切回 **142.576 秒**，没记录到提前回退。切回提示和 switch-back 日志均已收到；采集脚本预期了另一条正常提示，提前停止，因此没有收集切回后的持续呈现窗口。手机接外部电源，所有热状态采样均为 **0**；电池温度由 **29.8 °C** 到 **30.3 °C**。电池传感器不是外壳温度，单一顺序的短时抽测不能分离增强带来的温升或功耗，也未完成 30 分钟持续测试。

| 路线 / 采样起点 | 14 秒内关联窗口呈现 | 相邻间隔 P95 | ≥49 ms 间隔 |
| --- | ---: | ---: | ---: |
| 原画约第 10 秒 | 375（26.79 次/秒） | 50.00 ms | 127 |
| 原画约第 40 秒 | 381（27.21 次/秒） | 50.01 ms | 117 |
| Google 约第 12 秒 | 568（40.57 次/秒） | 33.36 ms | 4 |
| Google 约第 97 秒 | 565（40.36 次/秒） | 33.35 ms | 5 |

持续组不开录屏。从四个 18 秒 Perfetto trace 中分别取中间 14 秒，按应用窗口和 SurfaceFlinger 共用的 token 取实际呈现。Google 组窗口事件超过素材的约 29.97 fps，因而表中数值不能解释为源视频帧率。没有逐帧确认这一场的源画面更新，**不报告视频掉帧率**。

**无标记实拍画质尝试。** 两次共读回 85 张完好的系统截图（其中一场 USB 掉线），没有截图通过原先锁定的第 24、49 帧同帧门槛。原先 1080p 的内容门槛在把参考先缩到手机显示尺寸时也会误拒绝已知同帧的两张双三次正样本，因此保留失败结果，不放宽阈值或给无标记组打分。

**带帧号的采集预检。** 同源 72 帧的诊断副本把帧号放在评分区域外。主机用同步位、反码读取，72/72 帧编号正确。USB 中断前只收到 11 张完整原画截图，其中 8 张通过帧号和场景一致性检查，没有收到可配对的增强截图。因此本轮**没有实拍画质分数**。下次先用短录屏验证同帧采集，再针对少量目标帧做无损读回，减少 USB 传输；持续阶段需要数源帧，并补满 30 分钟。

**短录屏配对：离线复核。** 对三段既有 Pixel 合成编号片录屏重新解码，2,667 张录屏帧的编号与原记录一致。在主机上把带编号的戈达德片分别按三种起点做短录屏对照，固定裁切 `1344:756:0:303`，三段共有 72 个编号；将裁切下移 29 像素后，84 张全部拒绝。无损评分的主机对照也拒绝了错帧、同步位/反码损坏、透明像素和正确编号配错误场景。带编号片重新编码后，评分区的亮度已有变化，后续画质结论只适用于这份诊断输入。录屏只用于配对；实拍评分仍需真机 `display-decision` / `switch-back` 日志约束三段路线，并只比较同编号的无损截图与插值参考。此次没有新增真机画质分数。[下载离线验证结果和输入摘要（JSON）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/d88c93b3e6d7624e21134b8d1b06e58a/pixel-goddard-recording-preflight-20261207.json)。

**真机短录屏：同帧配对已通过。** 同一台 Pixel 用同一份带编号的戈达德片完成原画 → Google → 原画。应用的 display-decision 和 switch-back 属于同一请求；三个约 7 秒的固定裁切录屏分别解出 177、264、181 张有效画面，共同出现的源编号有 **68 个**。录屏中相邻可读编号变化的间隔 P95 分别为 52、66、51 ms；这些是录屏样本，不能据此计算源视频或面板掉帧。先纠正 ADB 远端命令参数，再抓无损截图时，设备在原画阶段从 USB 断开，未取得可评分的三路图。30 分钟用的无标记片源已在主机核对 57,600 个视频时间戳；这场录屏只做短时配对。[查看第 24 帧三路录屏图（仅用于核对配对）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/6974d392bfb2df052e5a84d9ce1ab91c/pixel-goddard-recording-frame24-20261207.jpg) · [下载三路帧号、切换日志和复核摘要（ZIP）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/dd90510a35f90de807710b8a7dd4ca4e/pixel-goddard-physical-pairing-20261207.zip)。

**真机无损同帧：这份素材上 Google 的参考分更低。** 同一台 Pixel 用同一份 960×540 的带编号航拍片完成原画 A → Google B → 切回原画 A′。同一播放请求的切换日志确认 B 实际显示了 **30.468 秒**。三个阶段分别在设备端保存 36 张系统截图，用固定的 1344×756 视频矩形裁切；帧号在评分区域外。通过帧号和场景校验后，共有 **5 个共同源帧：7、18、28、55、65**。15 张 PNG 均为无损截图，A 与 A′ 的同帧 PNG 逐字节相同。

| 同一高清参考，5 帧的亮度 PSNR | 中位数 |
| --- | ---: |
| Pixel 原画 / 切回原画 | 35.76 dB |
| Pixel Google 预览 | 33.41 dB |
| 主机双线性 | 37.12 dB |
| 主机双三次 | 37.68 dB |

Google 在 5/5 帧都低于三个对照；逐帧配对差的中位数为 **−2.23 dB**（相对 Pixel 原画）、**−4.12 dB**（相对主机双三次）。PSNR 衡量同一评分区域的像素与高清参考有多接近；这场只覆盖一个带编号的 72 帧诊断副本，不能外推到其他素材的主观画质、掉帧、温升或功耗。短录屏的 68 个配对帧未混入这次评分。

[查看第 28 帧对照图（JPEG，仅供查看）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/d3fcb6d83a884487c30d2c88f05e620b/pixel-goddard-lossless-frame28-20261207.jpg) · [下载 15 张原始 PNG 裁切、两份评分输入、逐帧数据和复算脚本（ZIP，约 21 MB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/0f39ed99132efbcca475d618ac60767e/pixel-goddard-lossless-same-frame-20261207.zip)。解压后在包根目录运行 `python3 verify-scores.py raw`（需 Pillow 和 FFmpeg）；已从该包复算，评分 JSON 与归档数据一致。

#### 真机连续播放：Google 预览通过本轮 30 分钟验收

同一台 Pixel 9 Pro XL、同一个独立播放器，改用 **无帧号**的 960×540、30000/1001 fps、约 32 分钟航拍循环片（72 个源帧重复 800 次，AAC 静音）。原画 → Google → 原画全程在前台。手机本地守护脚本检查亮屏、前台、供电和热状态，并按时切回原画；采集不依赖 USB 持续在线。

| 观察项 | 实测 |
| --- | --- |
| 增强路线持续时间 | 同一请求、同一片源的 `display-decision` 到 `switch-back` 为 **1,803.974 秒**；媒体时钟推进 **1,803.960 秒**，没有提前回退记录。 |
| 画面抽查 | 三条路线 10 个抽查窗口共 **30/30** 个无损裁切回读并通过哈希校验。增强阶段的 7 个抽查点覆盖切入至第 30 分钟；各窗口的 3 张图像 RGB 均有变化。切回 12 秒后仍观察到变化。 |
| 温度和供电 | 增强阶段 **62 次**采样，最大间隔 **31 秒**；Android 热状态均为 **0**，电池传感器从 **29.2 °C** 升至 **31.3 °C**。系统一直报告外部供电、电量 100%。 |

这次通过的是单台借测机、单一素材、外部供电条件下的增强持续和原画回切。画面是离散抽样，不能用来推算源帧掉帧、所有时刻的播放节奏或音画同步。没有测外壳温度，也没有做等时原画对照来分离增强带来的温升或耗电。结合上面的 5 帧画质结果，Google 路线继续作为实验选项，CMP Demo 保持原画为默认。

[查看切入前、第 30 分钟及切回后的画面裁切](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/a3ae4cc8cec1d6d80aea624ed211917f/pixel-goddard-30m-soak-samples-20261207.jpg) · [下载原始裁切、切换及温度日志和复算脚本（ZIP，约 4.5 MB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/383998e2ebf87e87876c0316fa79bbfc/pixel-goddard-30m-soak-evidence-20261207.zip)。解压后运行 `python3 verify.py`，无需额外依赖。

**持续测试画面（不用于画质评分）：左为原画，中央和右侧分别为刚切入和切回之前的 Google 预览。** [查看截图对比](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/08786e4078daf9d2203ee8f8a3b3a584/pixel-goddard-preview-samples-20261207.jpg)

[下载完整裁剪截图、逐事件数据、帧号预检和复算脚本（ZIP）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/285f34cb2e22e4616129695b1dc4807d/pixel-goddard-sustained-evidence-20261207.zip)。解压后运行 `python3 verify-soak.py`。

## CMP Android Demo：引入 Google 客户端会增加多少包体

**代码接到哪一层。** 主干的[独立 debug 示例](https://github.com/AmatsuZero/ondevice-ai-kit/blob/334c9ed8384e251a3ef0f402a641289472e0308d/examples/android-realtime-sr/build.gradle.kts#L30)只有显式打开 `enableGoogleSr` 才包含 [Google 可用性探针](https://github.com/AmatsuZero/ondevice-ai-kit/blob/334c9ed8384e251a3ef0f402a641289472e0308d/examples/android-realtime-sr/src/googleSr/kotlin/io/ondeviceai/realtimesr/GoogleSurfaceSession.kt#L48)。探针检查设备和模块，不处理视频帧；Pixel 的实际增强输出来自独立研究程序。正式 SDK 和[当前 CMP 播放页](https://github.com/AmatsuZero/ondevice-ai-kit/blob/334c9ed8384e251a3ef0f402a641289472e0308d/demo/androidApp/src/main/kotlin/io/ondeviceai/demo/MainActivity.kt#L403)都还没有接入 Google 或 OEM 增强播放。

在主干 `334c9ed8384e` 的 CMP 宿主（`:demo:androidApp`）上，只添加 Google 增强客户端 `16.0.0-beta09`，arm64 debug APK 比原包增加 **33,010 字节（32.24 KiB）**。这是打进宿主的增量；没有调用增强 API，也没有安装 APK 或下载设备侧模块。

| 同一份源码，按实际构建顺序 | APK（字节） | 相对原包 | DEX 中定义的类 |
| --- | ---: | ---: | ---: |
| A1：原包 | 82,696,210 | — | 23,109 |
| B：添加增强客户端，同时解析到新版 basement | 82,729,220 | +33,010 | 23,173 |
| C：仅把已有的 basement 从 18.4.0 升到 18.9.0 | 82,712,586 | +16,376 | 23,125 |
| A2：恢复原依赖 | 82,696,210 | 0 | 23,109 |

**增量来自哪里。** 把 B 与 C 比，运行时依赖图只多增强客户端，APK 又增加 **16,634 字节**，DEX 多 48 个类，其中包括 `EnhancementClient`。B 相对 A1 的 33,010 字节中，ZIP 各条目的压缩后长度之和增加 25,747 字节，余下 7,263 字节在条目数据以外。四包均为 16 个 DEX；9 个原生库文件和 30 个 assets 条目逐一核对均未改变，打包后的 manifest 也相同（minSdk 26、targetSdk 36）。

**如何排除增量打包的干扰。** 首轮复用同一应用构建目录时，即使撤回依赖，APK 仍比原包多出 6,367,881 字节，而所有 ZIP 条目的长度、压缩方式及 CRC 都已恢复。这一轮不计入结果。表中四次构建各自从空的应用模块输出目录开始，使用相同的 JDK 17、Gradle 9.4.1、AGP 9.1.0 和 arm64 参数；A1 与 A2 的整包 SHA-256 完全相同。此结果不能推算 release/R8、AAB 商店下载体积、首次设备侧模型流量或启用后的画质。

[下载四场包体 CSV](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/eb1e31da2475ca8d527d3f90556f9e71/cmp-beta09-arm64-debug.csv) · [下载复核资料：依赖与 DEX 类清单差异、变更条目哈希、构建条件和分析脚本（约 6 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/afa98a3d4614a13ed5fc77ee0a88db19/cmp-beta09-arm64-evidence.zip)。

## 华为 AV Pipeline：随包视频模块增加多少体积

以[华为官方 Java 播放样例](https://github.com/HMS-Core/hms-av-pipeline-demo/tree/ae4602ba9f5848bb94970cfa4f1fd9084fe34e2d/java)做对照，**同时内置基础模块和 CV 视频模块，比只保留客户端多 14.32 MiB**。如果已带基础模块，单加 CV 是 **6.27 MiB**。这是签名 debug APK 的实际文件大小。A 组已经含华为客户端和样例 UI，因此这组数字不能代替 CMP Demo 从零接入的增量，也不是商店下载大小。

| 包内配置 | APK（MiB） | 比上一行多（MiB） | 内含模块 APK |
| --- | ---: | ---: | ---: |
| A：Java 客户端、AIDL 和 dynamic-api | 8.16 | — | 0 |
| B：A + 本地加载器、基础框架与播放器 | 16.21 | 8.05 | 3 |
| C：B + CV 视频模块 | 22.48 | 6.27 | 4 |
| D：C + 声音事件检测（完整样例） | 29.90 | 7.42 | 5 |

**宿主只打 arm64 能缩小这个包吗？** 给 C 仅加宿主 `abiFilters 'arm64-v8a'` 后，成品仍是 **23,570,753 字节**，整包 SHA-256 与 C 相同。再移除过滤并干净重建，第三个包也逐字节相同。外层 APK 的 `lib/` 没有原生库；框架、播放器和 CV 的原生库在 `assets/dynamic_modules/` 下的模块 APK 内，每个都保留 `arm64-v8a`、`armeabi-v7a` 两套，模块本身和官方 AAR 中对应入口逐字节一致。宿主的 ABI 过滤没有裁剪这些模块。本轮未改动或重签厂商模块。

**如何复核。** 六次构建保持同一份播放代码、资源、构建工具和签名，以 1,048,576 字节为 1 MiB。七个 AAR 已与华为 Maven 公布的文件逐个核对。另从固定上游提交和公开依赖按 README 在空目录重建，完整样例与 D 组的签名 APK 逐字节一致。[构建配置与复现命令](https://github.com/AmatsuZero/ondevice-ai-kit/tree/8662bd5aca929eb9827d3a48377b14b286a4116f/probes/android-huawei-avpipeline) · [下载六次大小、逐模块摘要、ZIP 条目差异与输入来源](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/580f69f8c3663f7e3bb31f1dd80c6b72/huawei-avpipeline-size-20261201.zip)。

这给选型提供的是**随包交付的大小预算**：做视频对照可先把声音检测从实验配置中单列。A/B 能编译不代表目标手机能在线取得所缺模块，C 能编译也不代表能在华为手机输出增强画面。仍须在匹配的设备上用同片做关 → 开 → 关对照。

### 在实际 CMP Demo 中：最低版本、包体与权限（2026-12-01）

**当前 Demo 的最低版本是 Android 8.0（API 26），无法直接加入这版华为客户端。** 在同一份 CMP 宿主上，只加客户端、以及加齐视频模块，两组都在合并 manifest 时失败，没有生成 APK：`avpipelinesdk:6.0.0.302` 声明最低 API 28。没有使用 `tools:overrideLibrary`。以下只在隔离构建中将最低版本提高到 Android 9（API 28），正式 Demo 和 SDK 配置未改。

| 最低 API | CMP arm64 debug 配置 | 签名 APK 大小（字节） | 相比上一配置 |
| ---: | --- | ---: | ---: |
| 26 | 当前 Demo，不带华为 | 82,696,210 | 基线 |
| 26 | 仅客户端 / 客户端 + 基础 + CV | 均未出包 | manifest 拒绝 |
| 28 | A1，不带华为 | 105,501,094 | API 28 的对照基线 |
| 28 | B，加入客户端 | 105,681,550 | +176.23 KiB |
| 28 | C，再加基础模块 | 114,117,241 | +8.05 MiB |
| 28 | D，再加 CV 视频模块，不含声音检测 | 120,689,061 | +6.27 MiB |
| 28 | A2，撤回全部华为依赖 | 105,501,094 | 与 A1 逐字节一致 |

**同为 API 28，完整视频配置比空白宿主增加 15,187,967 字节（14.48 MiB）。** 如果直接和当前 API 26 原包相比，会看到 36.23 MiB 的差距。其中 21.75 MiB 在没有任何华为依赖时就已出现：这批 debug 包的 16 个 DEX 从 ZIP 压缩存储变为未压缩存储。上节官方样例的 14.32 MiB 是从已带客户端开始算的。上述数字均为 APK 文件大小，不能直接用作 release 或商店下载量。

**依赖和权限。** 同为 API 28，运行时依赖从 185 个变为 191 个，增加 6 个华为组件，原组件没有被替换，`appcompat` 仍为 1.6.1；编译时组件从 96 个变为 113 个。完整包增加 146 个 DEX 类，原宿主的 9 个 arm64 原生库和 30 项 assets 字节不变。4 个嵌套模块 APK 均与华为 AAR 中的原件一致。客户端新增对 `com.huawei.hms`、`com.huawei.hwid` 的包查询；基础模块还带入了没有 `maxSdkVersion` 限定的 `android.permission.READ_EXTERNAL_STORAGE` 声明。这里只检查了最终 manifest，没有观察到应用请求或获准该权限。

**选型影响。** 保留正式 Demo 的 API 26 支持。拿到匹配的华为真机后，先用独立实验包在同一段实拍上做原画 → 增强 → 原画对照，再决定是否值得接入。这次只验证了构建和包内容，没有测华为真机画质、帧率或海外可用性。

[固定版本的实验配置与复现命令](https://github.com/AmatsuZero/ondevice-ai-kit/tree/fb1857b74e7c80bd396d3833310971c45e64534b/probes/android-huawei-avpipeline/cmp-package) · [下载实测证据（ZIP，约 141 KiB）](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/uploads/b1674d974cbed6c1619fd3f25cacdcfc/cmp-huawei-avpipeline-package-20261201.zip)。解压后运行 `python3 verify.py` 可复核两组最低版本失败记录、包体差值、权限和 DEX 压缩方式；包内含依赖图及文件摘要，不含 APK 或 AAR。

## 预研结论与后续验收

本轮回答的是「普通第三方播放器能否调用官方接口，并在真实播放中呈现增强结果」。Pixel 即是有效正例；原 SPEC 的多品牌、多 SoC 样本用于评估覆盖和产品化，不用于否定已验证的正例。

| 决策 | 已有证据 | 什么情况再继续 |
|---|---|---|
| Google Media Enhancement：保留独立实验（Conditional Go） | 真机增强画面为 E4；Pixel 9 Pro XL 的 30 分钟持续与回切已单项验证。该实拍的 5 帧亮度 PSNR 没有优于同帧原画和双三次。没有测齐逐源帧节奏、音画同步、相对功耗和多素材收益，不能标为完整 E5。 | 如果要继续判断画质，原 Pixel 即可复测代表性片源。需要评估覆盖时，再选名单内非 Pixel。 |
| 荣耀、华为：暂缓生产接入 | 荣耀 Magic8 的框架读到了开关，但普通测试包未命中 VPP 白名单；华为已编译样例，尚无匹配真机增强证据，且使用该版本会抬高 CMP 当前的最低 API。 | 荣耀获准后回原 Magic8；华为有符合芯片和系统条件的机器、且业务需要时再测。 |
| 小米、OPPO、三星等厂商自有功能：留作候选 | 系统或指定 App 有功能，并不能证明普通播放器可以主动调用或拿到增强画面。 | 厂商确认公开接入、合作授权或提供可复现样例后，再针对对应 ROM 验证。 |

**当前选型：CMP / SDK 维持原画，官方超分暂不默认接入（No-Go）。** 不因名单命中或增加一个品牌就改变默认路线。只有业务提出明确的画质或覆盖目标，才开启下一轮，并按同片同帧画质、播放节奏、音画同步、等时原画功耗/温升和真实目标机型覆盖一起验收。没有业务设备权重，不给出覆盖率百分比。
