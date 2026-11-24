# OnDevice AI Kit 项目 Wiki

**2026-11-24** · 新版主干 Demo 在 iPhone 上完成 TTS 与文件 ASR 生命周期复验，6 项用例通过。Android 新版 Demo 的四项 TTS 交互和可选 Sherpa 文件转写交互均通过模拟器验收，Qwen 固定语料完成 65/65 条。同一 Android 组合包已连续完成 WAV 转写、音色 A 转换和 AAC/M4A 转写，并完成 340 秒文件转写。麦克风入口也已在模拟器识别固定有声输入。目标真机质量、资源与发布仍待验收。[新版 Demo](当前Demo界面与使用-2026-11) · [文件 ASR](音频文件转写-ASR) · [W3 验收](W3语音验收与后续改进)

2026-11-23 · [离线变声](离线变声)新增 iOS Core ML 试听和同机 CPU 耗时对照，附 Android 真机数据、双端截图与三种音色录音。

**截图补全（2026-11-22）：**[当前双端 Demo 图集](当前Demo界面与使用-2026-11)已补齐文件 ASR、离线变声、图像理解、视频与身份活体预览，以及模型和记录页；各专题页同步展示当前状态。

**2026-11-22 更新：**[当前双端 CMP Demo 截图与使用](当前Demo界面与使用-2026-11)，含 Android 文件超分默认接入修复、模型导入与真实导出，及 iOS 设备条件。

本 Wiki 持续记录 iOS / Android 端侧 AI SDK 的项目背景、设计、Demo 和进展。

- [项目介绍与能力说明 2026-10](项目介绍与能力说明-2026-10)
- [2026 年 10 月双端项目月报](项目月报-2026-10)
- [Foundation 路线图](https://github.com/AmatsuZero/ondevice-ai-kit/blob/feat/sdk-foundation/docs/ROADMAP.md)
- [F01–F12 专项跟踪](https://github.com/AmatsuZero/ondevice-ai-kit/blob/feat/sdk-foundation/docs/validation/foundation-tracking.md)
- [GitLab Wiki 镜像](https://clients-gitlab.ugreeniot.com/home/common/ondevice-ai-kit/-/wikis/Home)

当前基础阶段 10/12；最终发布状态 `open/not-ready`。后续更新先修改仓库中的介绍材料或月报正文，再同步两端 Wiki。

## 语音能力验收进度 · 2026-11-24

- [W3结果与改进跟踪](W3语音验收与后续改进)
- [音频文件转写 ASR](音频文件转写-ASR)
- [麦克风语音识别](麦克风语音识别)
- [交付与验收状态](交付与验收状态)

| 能力 | 已完成 | 待完成 |
| --- | --- | --- |
| TTS | 新版 iOS Demo 生命周期；新版 Android 模拟器的完成、活动取消、重入和回前台 1 秒取消态观察 | 目标设备音频、音质与资源测量 |
| 文件 ASR | 新版 iOS Demo 的固定文件导入、识别、取消、重入和后台恢复；Android 可选 Sherpa 在模拟器通过 WAV、AAC/M4A 与取消流程，组合包完成 340 秒全长转写，另有 Qwen 固定语料 65/65 | 跨段错词、重复半句、目标设备质量与资源预算 |
| 麦克风 ASR | Android 可选 Sherpa 在模拟器逐字识别合成短句，活动取消、重入和后台取消通过 | 目标设备实录、环境噪声与音质 |

**新版 Android Demo 的 TTS、文件 ASR 和麦克风 ASR 三项交互均已通过模拟器验收。** iPhone 真机已复验 TTS 与文件 ASR。W3 仍跟踪转写错词、目标设备资源预算与正式发布条件。[W3 issue](https://github.com/AmatsuZero/ondevice-ai-kit/issues/15)
