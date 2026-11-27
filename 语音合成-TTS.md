# 语音合成 TTS

## 11 月 24 日 · Android 新版 Demo TTS 交互已验收

主干新版统一 Demo 在 Android API 37 arm64-v8a 模拟器完成 TTS 播放完成、活动取消、取消后重入，以及后台取消后回前台连续 1 秒保持取消态。四个结果字段与总状态均通过，宿主耗时 23.559 秒，独立只读复审通过。测试源码仍在主干本地工作副本。原模拟器主包、测试包和 runner 已按 SHA-256 恢复。

`RUNNING` 表示 UI 活动态，首声延迟、物理声音、音质和产品资源预算仍待测量。后台恢复的观察窗口为 1 秒。Android 文件入口与长音频、有声 ASR、目标设备质量和发布条件继续开放。

[下载 Android TTS 验收摘要](assets/demo-20261124/android-main-tts-acceptance.json) · [下载原始结果与复审](assets/demo-20261124/android-main-tts-evidence.zip)

## 11 月 24 日 · 主干新版 Demo 真机复验

普通主干工程在 iPhone 16 Pro Max（iOS 27.2.1）的独立包完成 `testSpeechEntryTtsCompletesCancelsAndReenters`，用时 43.197 秒。原生完成、活动取消、取消后重入、后台取消与回前台不自播断言通过。该用例覆盖功能生命周期，听感与资源另待测量。[下载验收摘要](assets/demo-20261124/main-speech-ui-acceptance.json)

语音合成把一段文字读出来，适合操作反馈、内容朗读和无障碍交互。业务侧提交文本、语言和可选的 voice ID，SDK 把请求交给选定的语音后端，返回完成或取消结果。页面不需要直接处理两端各自的合成器回调。

## 为什么先接系统语音

iOS 使用 `AVSpeechSynthesizer`，后端为 `apple.avspeech`；Android 使用系统 `TextToSpeech`，后端为 `android.text-to-speech`。系统方案可以利用设备已经安装的语音，避免业务一开始就承担大模型体积和推理适配成本。

两端可选的语言、音色和语音包随设备而异。Android 后端选择已安装、无需网络的 voice；iOS 根据系统提供的语言和 voice 查询可用性，接口本身不作通用离线保证。某个语言的 voice 能列出来，也仍需在目标设备验证实际朗读。

| 接入事项 | iOS | Android |
| --- | --- | --- |
| 后端模块 | `ODAIKitAppleSpeech` | `backend-system-tts` |
| 语言与音色 | 查询系统 voice，并匹配 locale | 查询系统 TTS 引擎与已安装 voice |
| 取消 | 停止当前 utterance，按对应任务交付终态 | 按任务 ID 停止合成并收束回调 |
| 权限 | 朗读文本无需录音权限 | 朗读文本无需 `RECORD_AUDIO` |

SDK 将 TTS 与 ASR 分开选择。同一业务可以使用系统朗读，同时选择本地 Whisper 识别。以后接入其他合成引擎时，可以新增独立后端，继续沿用文本请求和任务接口。

## 在 Demo 中朗读

![Android 当前 CMP TTS 详情，2026-11-22](assets/demo-20261122/android-tts-20261122.png)

Android API37 模拟器，2026-11-22。当前为空文本、IDLE；截图未触发朗读。旧 iOS 界面为历史版本，当前统一入口见[图集](当前Demo界面与使用-2026-11)。填写语言，选择默认或明确的后端，输入文本后开始朗读。运行中可以取消；更换后端或离开页面前，先结束当前任务。音频会话与其他播放器、录音器的协调由宿主处理。

**TODO：补充 Android TTS 选择音色与朗读中的截图，以及 iOS 完整结果页截图。**

## 怎样看音质和性能

语音是否自然，主要取决于系统引擎、voice 和文本类型。中文数字、日期、英文缩写和中英混排，往往比普通短句更能暴露问题。业务应选择自己的典型文本试听，核对读音、停顿、语速与可懂度。

朗读总时长受文本长度和语速影响。性能表应分别列出“点击到首段声音”的启动延迟，以及整段播放时间。**TODO：补齐双端固定文本/voice 的首声延迟、音质试听结果、离线语言矩阵和资源数据。**

## 进一步阅读

- [Apple 语音后端](https://clients-gitlab.ugreeniot.com/home/common/ondevice-ai-kit/-/tree/feat/sdk-foundation/apple/Sources/ODAIKitAppleSpeech)
- [Android 系统 TTS](https://clients-gitlab.ugreeniot.com/home/common/ondevice-ai-kit/-/tree/feat/sdk-foundation/android/backend-system-tts)
- [语音桥接与 Demo](https://clients-gitlab.ugreeniot.com/home/common/ondevice-ai-kit/-/blob/feat/sdk-foundation/docs/validation/speech-demo-bridge.md)
- [返回项目介绍](项目介绍与能力说明-2026-10)
