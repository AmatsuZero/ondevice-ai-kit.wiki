# OnDevice AI Kit 项目 Wiki

端侧 AI SDK（Android API 26+ / iOS 15+）：提供**零 Swift 胶水 KMP SDK（`io.ondeviceai:kmp-*`）**与底层原生模块，覆盖视频超分、实时超分、人脸、语音、离线变声、多模态与身份能力，以及对应的 Demo、验收与交付记录。

**最新状态（2026-12-24，`main` `83fe2ee2`）**：已完成 `kmp-core` 统一能力协议（`CapabilityBackendProvider`、`CapabilityClient`、`CapabilityExecutionMetadata`、`CapabilityExecutor`）、iOS 实时超分 `CuNNy`（Metal）与 `VideoToolbox` 2× 下沉及默认 Demo 切换（移除 4 个重复 Swift/Metal 文件），修复 `VideoSuperResolutionClient.process()` 与 `processAsFlow()` 在取消/提前结束时的输出租约泄漏，并完成 iPhone 16 Pro Max（iOS 27.3.1）`VideoToolbox` 2× 真机验收（`960×540` `420v`/padding 探针 + 默认 Demo 递增 `presentedTime` 回执）；`0.4.0-SNAPSHOT` 已由 CI 流水线重新发布。正式版发布仍需完成 iOS 26.x / 长时播放、多设备质量矩阵、身份校准与第三方通知/复审门槛，详见 [交付与验收状态](交付与验收状态) · [视频超分辨率](视频超分辨率)。

GitHub Wiki 使用扁平页面名，分类导航见右侧 _Sidebar。

## 从这里开始

- [SDK 架构设计](SDK架构设计) — 四层架构、12 个 KMP 模块拓扑、iOS 内嵌静态 CBridge 原理与 `BackendPreference` 路由
- [SDK 接入与构建](SDK接入与构建) — 私有 Nexus 匿名配置、`commonMain` 依赖按需裁剪、各能力完整调用示例与发布验证命令
- [SDK API 参考](SDK-API参考) — 全部 12 个模块公开 API 签名、错误模型与内置 `backendId` / `engineFamily` 速查表
- [项目介绍与能力说明](项目介绍与能力说明-2026-10) — 背景用途与能力概览
- [当前 Demo 界面与使用](当前Demo界面与使用-2026-11) — 双端截图与操作说明

## 能力专题

- **语音**：[麦克风语音识别](麦克风语音识别) · [音频文件转写 ASR](音频文件转写-ASR) · [语音合成 TTS](语音合成-TTS) · [离线变声](离线变声)
- **图像与身份**：[人脸检测与关键点](人脸检测与关键点) · [人脸身份验证](人脸身份验证) · [人脸图库检索](人脸图库检索) · [活体检测与防翻拍](活体检测与防翻拍)
- **视频与多模态**：[图像理解与问答](图像理解与问答) · [短视频内容理解](短视频内容理解) · [视频超分辨率](视频超分辨率)

## 状态与记录

- [交付与验收状态](交付与验收状态) — 已接受证据与剩余门槛
- [语音能力验收：结论与关闭条件](语音能力验收与后续改进)
- [语音能力验收时间线 · 2026-11](语音能力验收时间线-2026-11) — 按日原始记录

## 月报

- [2026 年 10 月项目月报](项目月报-2026-10)
- [2026 年 11 月项目月报](项目月报-2026-11)

> 维护约定：新内容先写入对应专题页，再更新本页的一行状态；周报与月报放入「月报」分类。
