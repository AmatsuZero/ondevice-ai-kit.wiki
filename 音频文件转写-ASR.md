# 音频文件转写 ASR

## 11 月 24 日 · Android 新版 Demo 文件转写

基于主干 `2224599` 的本地 Demo 候选启用 Sherpa Whisper 后，在 API 37 arm64 独立模拟器从系统文件选择器导入 WAV 和 AAC/M4A，录音权限始终未授予。两个 17 秒文件均完成转写，三个参考短语按序出现。选片取消保留原文件，活动取消、取消后重入、退后台取消和回前台保持取消态均通过，17 秒静音返回 `NO_SPEECH`。

上述短文件和取消用例使用 Sherpa 单独构建。随后在同时启用 Sherpa 与 OpenVoice 的新版 Demo 中，同一进程依次完成了 WAV 转写、音色 A 转换和 AAC/M4A 转写。两个后端共享 ONNX Runtime 1.28.2；关闭 Sherpa 后，默认 APK 与修复前逐字节一致。

340 秒输入由同一份 17 秒英语音频重复 20 次构成。全长转写用时 10.643 秒（点击至界面完成），20 轮都有输出。以 360 个参考词计，统一大小写、标点及 seven/7 后有 6 个替换、2 个删除、12 个插入，词错误率 5.56%。短句切片也会多输出半句。这个分数只描述该合成文件。 [下载组合包、长文件原文与内存采样](assets/demo-20261124/android-speech-combined-and-long-file.json)

![Android 新版 Demo 选择 AAC/M4A 后的 Sherpa 转写结果，保留重复半句](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/assets/demo-20261124/android-demo-file-m4a.png)

[下载模拟器验收摘要](assets/demo-20261124/android-demo-file-summary.json)

## 11 月 24 日 · 主干语音生命周期真机验收

主干新版统一 Demo 已在 iPhone 16 Pro Max（iOS 27.2.1）的独立包 `io.ondeviceai.main.nov24` 上完成语音功能复验。4 项导航/输入/选文件取消通过，TTS 完成、活动取消、取消后重入及后台恢复用例通过；文件 ASR 完成导入、取消保留输入、真实识别、活动取消、原文件重入及后台恢复用例。最终文件 ASR 实际执行 1 项，通过 1 项，失败与跳过均为 0，用时 43.070 秒。

固定输入是既有合成 CAF，本轮未采集麦克风。测试耗时包含 UI 操作和等待；文本准确率、资源和发布验收继续按各自证据记录。代码基线为 `2224599` 加主干本地未提交改动。临时文件共享配置已恢复，夹具回读摘要相同。

[下载本轮验收摘要](assets/demo-20261124/main-speech-ui-acceptance.json)

## 11 月 24 日 · iPhone 上的文件识别入口

在「主干 Demo」的「探索 → 语音识别」中，先把语言设为与录音一致，再点「选择音频文件」。页面提示“转写文件时无需打开麦克风”。尚未选择音频时，「识别音频文件」按钮禁用。

![iPhone 文件 ASR 页面，显示语言、后端权限、文件选择和禁用的识别按钮](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/assets/demo-20261124/ios-main-file-asr.png)

真机 UI 测试打开了主干工作副本构建的独立包 `io.ondeviceai.main.nov24`，核对了上述提示、选文件控件和按钮状态。截图中的 Apple Speech 后端显示 `permissionDenied`。11:09 的截图检查当时未选择音频或执行转写；14:39 的后续生命周期结果见本页顶部。Android 可选 Sherpa 构建的文件输入见本页顶部。

文件转写适合把已经录好的语音转成文字：用户先从文件中选择录音，再等待识别结果。与现场录音相比，它的输入可以反复使用，便于校对文字，也适合做不同模型的效果比较。

## iOS：系统文件输入与本机识别

iOS 由宿主打开系统文件选择器，将选中的音频复制到可管理的临时目录，再交给 `apple.speech.recognizer`。原生后端使用 Speech 框架，并要求 on-device recognition；当设备或目标语言不支持本机识别时，返回不可用原因。

文件选择授权、Speech 授权和临时文件归属各自处理。文件输入不需要为了转写而打开麦克风。任务取消后，要等识别器完成收尾，才能删除仍被读取的副本。

## Android：本地模型与文件适配的边界

Android 有系统 on-device `SpeechRecognizer` 和独立的 sherpa-onnx / Whisper tiny int8 后端。系统后端按麦克风请求接入。Whisper 后端另外提供本地 PCM 输入方法，可接受调用方提供的 **16 kHz、单声道浮点样本，单段最多 10 秒**。

Android 新版 Demo 候选启用 `-PenableSherpaAsr=true` 后，在 **探索 → 语音识别** 选择音频文件，设置语言并点「识别音频文件」。宿主流式解码为单声道 16 kHz PCM，按最多 10 秒的窗口转写。当前验证覆盖固定 WAV 和 AAC/M4A，以及长文件的取消；其他容器、跨段词完整性和长文件的完整转写待验。默认构建仍使用系统麦克风 ASR。

Whisper 模型文件在本地校验后加载，Silero VAD 用来判断输入中是否包含语音。两者都由明确的模型资源提供，不在识别过程中隐式下载。

## 当前文件转写界面（2026-11-22）

进入 **探索 → 语音 → 语音识别**。iOS 在同一页提供文件和麦克风两种输入；选择音频文件不需要打开麦克风。

![当前 iOS 文件 ASR：语言、后端、选择文件与空输入禁用](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/assets/demo-20261122-supplement/ios-file-asr-controls-20261122.png)

iOS 27.2.1 模拟器的真实界面：文件未选择，所以“识别音频文件”禁用；后端当前显示 `permissionDenied`，没有转写结果。页面顶部的麦克风描述不改变下方文件输入的用途。

![当前 iOS 音频系统选择器，仅显示专用合成夹具](https://raw.githubusercontent.com/wiki/AmatsuZero/ondevice-ai-kit/assets/demo-20261122-supplement/ios-file-asr-picker-20261122.png)

系统选择器已实际打开并取消返回；图中仅为专用模拟器的合成夹具目录，音频 `tone` 可选，非音频文件置灰。本轮没有开始识别、录音或申请下载语言资源，不将这两张界面图当作识别成功或准确率证据。

Android 可选 Sherpa 文件入口的实测界面在本页顶部。

历史真机运行/取消证据保留为[2026-10-20 截图](https://clients-gitlab.ugreeniot.com/home/common/ondevice-ai-kit/-/wikis/uploads/8284ac1da7b892819a3417b12aaa5c87/ios-asr-cancel-demo-20261020.png)，当前界面以上图为准。

## 转写效果与耗时

清晰短句便于检查功能；真实业务还需要覆盖口音、远场、背景人声、数字和专有名词。中文常用 CER（字错误率），英文常用 WER（词错误率），两者都需要人工核对过的参考文本。

| 已有测量 | 结果 | 条件 |
| --- | --- | --- |
| Android Whisper 本地 PCM 请求 | p50 / p95：1807.033 / 1827.525 ms | TECNO KM9 / API35；固定合成英文，5 次预热、30 次测量；包含校验、VAD、原生解码器构造/解码/释放 |

这项测量属于指定安装版本和固定 PCM 输入，不代表任意文件、现场录音或新版后端的相同表现。

### 2026-11-09：同一公开英文输入的双端观察

现已完成公开自然英文短句的文件识别，并对同一组三段输入增加固定种子、目标 20 dB 信噪比的合成噪声。噪声输入与参考文本在运行前固定，两端收到相同 PCM 字节；Android 使用既有 Sherpa 生产源码，iPhone 使用 Apple Speech 文件路径。

| 20 dB 合成噪声试验 | 执行范围 | WER | CER |
| --- | --- | --- | --- |
| Android API 36 ARM64 模拟器 | 3 段音频，按既定上限分为 4 次请求，完成并关闭 | 14/59 = 23.73% | 28/268 = 10.45% |
| iPhone / Apple Speech | 相同 3 段音频，完成、排空并关闭 | 4/59 = 6.78% | 13/268 = 4.85% |

评分沿用既有 CER/WER 工具，使用 NFC、大小写折叠和 Unicode 空白规范化，保留标点。这是小型英文素材的描述性结果；合成噪声不代表真实环境噪声，不据此给后端排名或认定生产准确率。40 项夹具测试和 31 项评分工具测试通过。

Android 测试探针已通过默认语言回归和非法语言参数拒绝检查。后续 Apple 显式 zh-CN 已在真机完成三段 FLEURS 文件识别；两端同波形结果及限制见下节，不能继续记为仅构建/未实测。当前共享 Android Demo 的通用文件入口、长音频适配范围仍按上文说明。

**TODO：补充中文、更多说话人和真实环境噪声的独立评价，以及实时率（处理时间÷音频时长）、首轮/预热后耗时和完整资源预算。** [交付与验收状态](交付与验收状态)汇总了新的真机进程观察及其边界。

### 2026-11-10：中文、真实远场及持续观测

固定公开 FLEURS 中文三片的两端解码 PCM 逐字节相同；Apple CER **16/92**，Android Sherpa/Whisper tiny **44/92**。后端与分段策略不同，不能唯一归因模型。no-VAD 为53/92；base虽43/92但首片退步，按事前规则拒绝，生产模型与评分未改。

固定1906第二slice仅恢复152ms前缀后局部输出改变；没有独立crop reference，不据此宣称CER改善。AMI单一英文会议远场三片的六个端/片段组合跨不同run均已有真实观测：Android1/3 recognized、两次no-speech；Apple2/3 recognized、一次平台1110。原失败批次保留，不能拼成同批全成功，也不泛化为全部噪声质量。

持续测量分别完成Sherpa20轮/40次/600.503s（含506.508s paced idle），Apple FILE ASR20轮/40次/626.211590s（含593.928s paced idle）。采样进程RSS最大值分别457,220,096B与113,082,368B；Apple仅调用期间采样，不含系统Speech服务内存。它们不证明连续解码、true peak、GPU、能耗或生产预算。

**W3仍open。用户已选择继续改进，没有按当前质量限制关闭验收。** 后续由主代理提出有证据支持的单一改进方案及资源测量建议，不要求用户先制定技术阈值；不盲目扫模型或重跑同等实验。完整记录见[W3验收与后续改进](语音能力验收与后续改进)及[W3 issue](https://clients-gitlab.ugreeniot.com/home/common/ondevice-ai-kit/-/issues/15)。

## 进一步阅读

- [Apple Speech 后端](https://clients-gitlab.ugreeniot.com/home/common/ondevice-ai-kit/-/tree/feat/sdk-foundation/apple/Sources/ODAIKitAppleSpeech)
- [Android sherpa-onnx 后端](https://clients-gitlab.ugreeniot.com/home/common/ondevice-ai-kit/-/tree/feat/sdk-foundation/android/backend-sherpa-asr)
- [Android 固定输入测量条件](https://clients-gitlab.ugreeniot.com/home/common/ondevice-ai-kit/-/blob/feat/sdk-foundation/docs/validation/android-asr-resources-20261107.md)
- [受控噪声文件验收与评分条件](https://clients-gitlab.ugreeniot.com/home/common/ondevice-ai-kit/-/blob/feat/sdk-foundation/docs/validation/w3-controlled-noise-accepted-20261109.md)
- [返回项目介绍](项目介绍与能力说明-2026-10)
