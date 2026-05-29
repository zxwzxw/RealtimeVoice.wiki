# RealtimeVoice Wiki（中文）


## 1. 插件简介

`RealtimeVoice` 是一个 UE 5.6+ 插件，基于火山引擎（豆包）提供端到端实时语音对话：采集麦克风 → ASR 识别 → LLM 生成回复 → TTS 播放，全程蓝图友好。

核心能力：

- 端到端实时语音对话（麦克风输入 → AI 回复 → TTS 输出）
- 两种 LLM 模式：**豆包**（最快，一体化）或 **DeepSeek / 任意 OpenAI 兼容端点**（换大脑、保留豆包音频）
- 流式 ASR 文本 + 流式 AI 回复文本（适合直接刷 UI）
- 用户打断（说话或发文本即可打断 AI）
- 纯语音 / 纯文本 / 混合输入
- 开箱即用的 2D 播放，可选 3D 空间音效
- 内置 UMG 聊天 UI 基类
- TTS 音频事件可驱动 `MetaHumanAudioToFaceRuntime` 实现实时口型同步

---

## 2. 依赖与前置条件

- Unreal Engine `5.6+`
- 目标平台 `Win64`
- 内置依赖插件：`AudioCapture`（自动启用）
- 火山引擎「端到端大模型」服务的 **App ID** 和 **Access Key**
- （可选）DeepSeek API Key，或任意 OpenAI 兼容端点，用于 `LlmProvider = DeepSeek`

> 音频 I/O（ASR + TTS）永远走豆包。LLM Provider 只决定由谁生成回复**文本**。

---

## 3. 蓝图快速开始

1. 给任意 Actor 添加 **Realtime Voice Component**（`Components → + Add → Realtime Voice`）。
2. 在 Details → `Config` 中填 **App Id** 和 **Access Key**（必填），并选一个 **Speaker** 发音人。
3. 保持 `Auto Start On Begin Play = true`（默认）。点 Play 即自动开始对话，直接说话即可。
4. （可选）绑定 `On Asr Text`、`On Assistant Text`、`On Error` 等事件观察运行状态。

使用默认设置（`Auto Start On Begin Play`、`Auto Start Microphone` 都为 true）时，**完全不需要连任何蓝图节点**。

如需手动控制：

```
Event BeginPlay  ──►  Realtime Voice → Start Session
Event EndPlay    ──►  Realtime Voice → Stop Session
```

---

## 4. 三种输入模式

设置 `Config → Input Mode`：

| 模式 | 作用 | 说明 |
|---|---|---|
| `Audio`（默认） | 仅麦克风 | 什么都不用连，说话即可 |
| `Text` | 仅键盘 / UI | 把 `Recv Timeout (s)` 调大（如 60）；关闭 `Auto Start Microphone`；用 `Send Text` 驱动 |
| `Audio + Text` | 两者同时 | `Send Text` 会自动打断正在说话的 AI |

纯文本示例：

```
[Button OnClick]  ──►  Realtime Voice → Send Text(输入框 Text)
```

---

## 5. 蓝图事件

选中组件 → Details → `Events` 区域 → 点每个事件旁的绿色 `+`。

| 事件 | 触发时机 | 参数 |
|---|---|---|
| `On Session Started` | 会话建立 | — |
| `On Session Finished` | 会话结束（Stop 或服务端断开） | — |
| `On Error` | 出错时 | `Code`（int，<0=客户端 / >0=服务器）、`Message` |
| `On Asr Text` | 流式 ASR，每次给**累积全文**（适合刷 UI） | `Text` |
| `On Assistant Text` | 流式回复，每次给**累积全文**（适合刷 UI） | `Text` |
| `On Asr Final` | 用户一句话识别完成（适合存历史） | `Text` |
| `On Assistant Final` | AI 整段回复完成（适合存历史） | `Text` |
| `On Assistant Speech Start` | AI 开口（TTS 开始） | — |
| `On Assistant Speech End` | AI 说完单句（**不代表整段结束**） | — |
| `On User Interrupt` | 服务端检测到用户打断 | — |
| `On Tts Audio Started` | TTS 音频流开始（整段第一块） | `SampleRate`、`NumChannels` |
| `On Tts Audio Chunk` | 一块 TTS 音频（int16 LE，interleaved） | `Pcm16Bytes`、`SampleRate`、`NumChannels` |
| `On Tts Audio Finished` | TTS 流彻底结束（整段说完，非单句） | — |

> `On Asr Text` / `On Assistant Text` 每次给的是**累积全文**，可直接接 `SetText`，无需自己拼接增量。

常用调试连线：

```
On Asr Text       (Text) ──► Print String  "用户: {Text}"
On Assistant Text (Text) ──► Print String  "AI:   {Text}"
On Error   (Code, Message) ──► Print String  "ERR {Code}: {Message}"
```

---

## 6. 蓝图函数

### 会话

- `Start Session()` — 连 WebSocket + 启动会话 + 可选开麦
- `Stop Session()` — 结束会话 + 断开 WebSocket + 关麦
- `Is Session Active()` → bool
- `Get Current Asr Text()` → 当前正在识别的用户文本（累积）
- `Get Current Assistant Text()` → AI 正在生成的回复文本（累积）

### 与 AI 交互

- `Send Text(Content)` — 发文本作为用户输入；AI 正在说话时自动打断
- `Say Hello(Greeting)` — 让 AI 先打招呼
- `Interrupt Speaking()` — 立即让 AI 闭嘴（清空本地 TTS 队列并广播 `On Tts Audio Finished`）
- `Send Tts Text(Content)` — 让豆包 TTS 直接朗读指定文本，跳过豆包自己的 LLM（用于朗读外部 LLM 的回复；需在 ASR 结束后调用）

### 麦克风

- `Start Microphone()` / `Stop Microphone()`
- `Set Mic Muted(bMuted)` — 暂停上传音频但不关闭采集流

### LLM 提供方（运行时可切换）

- `Set Llm Provider(NewProvider, bClearDeepSeekHistory = true)`
- `Get Llm Provider()` → `Doubao` / `DeepSeek`
- `Clear DeepSeek History()` — 清空 DeepSeek 对话上下文

---

## 7. 参数含义

### 7.1 必填（`Config → 1 Required`）

| 参数 | 类型 | 默认值 | 含义 |
|---|---|---|---|
| `App Id` | String | — | 火山控制台 App ID。两种 LLM 模式下都用于 ASR + TTS。**必填。** |
| `Access Key` | String | — | 火山控制台 Access Key。**必填。** |
| `LLM Provider` | 枚举 | `Doubao` | 由谁生成回复文本。`Doubao` = 一体化、延迟最低；`DeepSeek` = 豆包 ASR + 外部 HTTP LLM + 豆包 TTS（多约 500ms）。音频永远走豆包。 |

### 7.2 音色（`Config → 2 Voice`）

| 参数 | 类型 | 默认值 | 含义 |
|---|---|---|---|
| `Speaker` | 枚举 | `ZhMaleYunzhou` | TTS 音色。内置：vv（女）、小荷（女）、云洲（男）、小天（男），或 `Custom`。 |
| `Custom Speaker ID` | String | — | 仅当 `Speaker = Custom` 时使用（`S_xxx` 或 `ICL_xxx`）。 |

### 7.3 人设（`Config → 3 Persona`）— 两个 LLM 共用

| 参数 | 类型 | 默认值 | 含义 |
|---|---|---|---|
| `System Prompt` | String（多行） | 一段温柔助手人设 | 描述 AI 是谁、性格、说话风格。**两个 LLM 都用同一份。** |
| `Bot Name` | String | `豆包` | AI 自称。**仅豆包生效。** |
| `Speaking Style` | String | 简洁自然 | 说话风格提示。**仅豆包生效** —— DeepSeek 请把风格写进 System Prompt。 |

### 7.4 DeepSeek（`Config → 4 DeepSeek`）— 仅当 `LLM Provider = DeepSeek` 时显示

| 参数 | 类型 | 默认值 | 含义 |
|---|---|---|---|
| `API Key` | String | — | DeepSeek API Key（`sk-...`）。 |
| `Model` | String | `deepseek-chat` | 模型 ID。 |
| `Endpoint` | String | `https://api.deepseek.com/chat/completions` | OpenAI 兼容端点。可换成 Ollama / OpenAI / Together 等。 |
| `Max History Turns` | int | `10` | 保留多少轮对话历史（0–30）。 |
| `Max Tokens` | int | `256` | 单次回复 token 上限（32–4096）。 |
| `Temperature` | float | `0.7` | 0=确定，1=自然，1.3=发散（0–2）。 |

### 7.5 ASR / 识别（`Config → 5 ASR`）

| 参数 | 类型 | 默认值 | 含义 |
|---|---|---|---|
| `Input Mode` | 枚举 | `Audio` | `Audio`=麦克风，`Text`=`Send Text`，`Audio + Text`=两者。 |
| `ASR End Smooth Window (ms)` | int | `600` | 用户停顿多少 ms 算说完。600=反应快，1500=慢稳（200–3000）。 |
| `Recv Timeout (s)` | int | `10` | 会话闲置超时。纯文本模式建议调到 ~60（10–120）。 |

### 7.6 高级（`Config → 6 Advanced`）— 一般保持默认

| 参数 | 类型 | 默认值 | 含义 |
|---|---|---|---|
| `City` | String | `北京` | 地点上下文。 |
| `TTS End Gap Timeout (s)` | float | `2.5` | 安全网：TTS 块间隔超时则强制结束整段。0=关闭（0–10）。 |
| `Resource ID` | String | `volc.speech.dialog` | 保持默认。 |
| `App Key` | String | `PlgvMymc7f3tQnJ6` | 公共默认值，保持不变。 |
| `WebSocket URL` | String | 豆包端点 | 豆包实时 WebSocket 端点。 |

### 7.7 组件行为与音频输出

| 参数 | 分组 | 默认值 | 含义 |
|---|---|---|---|
| `Auto Start On Begin Play` | Behavior | `true` | BeginPlay 自动 `Start Session`、EndPlay 自动 `Stop Session`，无需连线。 |
| `Auto Start Microphone` | Behavior | `true` | 会话建立后自动开麦（仅 Input Mode 含语音时）。 |
| `Auto Say Hello` | Behavior | `false` | 会话建立后 AI 主动打招呼。 |
| `Output Volume` | Audio Output | `1.0` | TTS 播放音量（0–2）。 |
| `External Audio Component (3D)` | Audio Output | 空 | 可选 `AudioComponent`，用于 3D 空间音效。留空=2D 播放。 |
| `TTS End Gap Timeout (s)` | Dialog | `2.5` | 组件级安全网，应对漏收的整段结束信号。0=关闭（0–10）。 |

---

## 8. 3D 空间音效

默认 TTS 以 2D 播放。需要 3D / 衰减时：

1. 给 Actor 添加一个独立的 `Audio Component`（任意空 Sound）。
2. 把它拖到 `Realtime Voice → Details → External Audio Component (3D)`。

AI 语音将从该组件播放，attenuation 和空间化随之生效。

---

## 9. UMG 聊天 Widget

插件内置聊天 UI 基类，省去手动连事件。

1. **New → Widget Blueprint**，父类选 `Realtime Voice Chat Widget`。
2. 在 Designer 里按需添加以下命名 widget（都可省略）：
   - `TextBlock` 命名 `CurrentUserText` —— 用户实时识别文本
   - `TextBlock` 命名 `CurrentAssistantText` —— AI 实时回复
   - `TextBlock` 命名 `StatusText` —— "Listening..." / "Speaking..." / "Idle"
   - `ScrollBox` 命名 `HistoryScrollBox` —— 历史对话
3. 在 Actor 蓝图里：`Create Widget` → `Add to Viewport` → `Bind To Voice Component(你的 RealtimeVoice 组件)`。

| Widget API | 用途 |
|---|---|
| `Bind To Voice Component(Voice)` | 绑定组件、开始实时刷新 |
| `Unbind From Voice Component()` | 解绑 |
| `Clear History()` | 清空历史容器 |
| `Append History Line(Speaker, Message, Color)` | 手动加一行 |

| 样式参数 | 默认值 | 含义 |
|---|---|---|
| `User Speaker Color` | 浅蓝 | "用户" 标签颜色 |
| `Assistant Speaker Color` | 浅绿 | "AI" 标签颜色 |
| `History Item Padding Y` | `6.0` | 消息间垂直间距（px） |
| `Status Listening` / `Status Speaking` / `Status Idle` | 🎤/💬/Idle | 各状态下 `StatusText` 显示的文字 |

Widget 事件 `On User Message Complete`、`On Assistant Message Complete`（都带 `Speaker`、`Message`）在一轮对话定稿时触发，便于做翻译或日志。

---

## 10. MetaHuman 口型同步联动

用 `MetaHumanAudioToFaceRuntime` 让 MetaHuman 脸跟随 AI 语音：

1. 给 MetaHuman Actor 添加 **MetaHuman Audio To Face Component** 并设置 Face 目标。
2. 在该组件上 **关闭 `Auto Play Audio`** —— 声音由 RealtimeVoice 自己播放。
3. 把以下三个 RealtimeVoice 事件连到 MetaHuman 组件：

```
On Tts Audio Started (SampleRate, NumChannels) ──► MetaHuman → Begin Audio Stream(SampleRate, NumChannels)
On Tts Audio Chunk   (Pcm16Bytes)              ──► MetaHuman → Feed Audio Stream(Pcm16Bytes)
On Tts Audio Finished                          ──► MetaHuman → End Audio Stream()
```

TTS 流为 `24000 Hz`、单声道、int16 小端，正好是 `Begin Audio Stream` 的默认期望值。

---

## 11. 常见问题

| 现象 | 排查 |
|---|---|
| `On Error(-1, "AppId 未填写")` | 填 `Config → App Id` / `Access Key`（第 2 步）。 |
| `On Error(-2, ...)` | Key 错或网络不通。 |
| 连上没声音 | 麦克风没授权，或不是默认设备。 |
| 有文本没声音 | 编辑器失焦静音 → Editor Preferences → "Mute Audio When Out Of Focus" = OFF。 |
| 反应太慢 | 把 `Config → ASR End Smooth Window (ms)` 调到 600。 |
| DeepSeek 不回复 | 检查 `API Key`、`Endpoint`、网络；确认 `LLM Provider = DeepSeek`。 |

---

## 12. 相关文档

- `Docs/BlueprintGuide.md`（中英对照快速参考）
- `Docs/UMG.md`（聊天 Widget 细节）
- `Docs/MetaHumanIntegration.md`（口型联动连线）
- `Docs/CppGuide.md`（C++ 用法）

---

## 13. Wiki 页面拆分建议

- `Home`（精简概览）
- `Blueprint Quick Start`
- `Parameter Reference`
- `UMG Chat Widget`
- `MetaHuman Integration`
- `Troubleshooting`
