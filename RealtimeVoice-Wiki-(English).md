# RealtimeVoice Wiki (English)

> GitHub Wiki draft (English)
>
> This document can be used directly as a GitHub Wiki home page or subpage content.

---

## 1. Overview

`RealtimeVoice` is a UE 5.6+ plugin for end-to-end realtime voice dialog powered by Volcengine (Doubao). It captures the microphone, streams it for ASR, generates a reply with an LLM, and plays back TTS — all blueprint-friendly.

Core capabilities:

- End-to-end realtime voice conversation (mic in → AI reply → TTS out)
- Two LLM modes: **Doubao** (fastest, all-in-one) or **DeepSeek / any OpenAI-compatible endpoint** (swap the brain, keep Doubao audio)
- Streaming ASR transcript and streaming assistant text (UI-friendly)
- User barge-in (interrupt the AI by speaking or sending text)
- Text input, voice input, or mixed
- 2D playback out of the box, optional 3D spatial audio
- A ready-made UMG chat widget base class
- TTS audio events that drive `MetaHumanAudioToFaceRuntime` for realtime lip-sync

---

## 2. Requirements

- Unreal Engine `5.6+`
- Target platform `Win64`
- Bundled dependency plugin: `AudioCapture` (enabled automatically)
- A Volcengine **App ID** and **Access Key** for the "End-to-End Realtime Voice (端到端大模型)" service
- (Optional) A DeepSeek API key, or any OpenAI-compatible endpoint, if you want `LlmProvider = DeepSeek`

> Audio I/O (ASR + TTS) always uses Doubao. The LLM provider only changes which model produces the reply text.

---

## 3. Blueprint Quick Start

1. Add a **Realtime Voice Component** to any Actor (`Components → + Add → Realtime Voice`).
2. In Details → `Config`, fill in **App Id** and **Access Key** (required) and pick a **Speaker**.
3. Leave `Auto Start On Begin Play = true` (default). Press Play — the dialog starts automatically; just speak.
4. (Optional) Bind events such as `On Asr Text`, `On Assistant Text`, and `On Error` to see what's happening.

With the defaults (`Auto Start On Begin Play`, `Auto Start Microphone` both true), **no graph wiring is required at all**.

Manual control instead of auto-start:

```
Event BeginPlay  ──►  Realtime Voice → Start Session
Event EndPlay    ──►  Realtime Voice → Stop Session
```

---

## 4. Input Modes

Set `Config → Input Mode`:

| Mode | What it does | Notes |
|---|---|---|
| `Audio` (default) | Microphone only | Nothing to wire — just speak |
| `Text` | Keyboard / UI only | Set `Recv Timeout (s)` higher (e.g. 60); disable `Auto Start Microphone`; drive via `Send Text` |
| `Audio + Text` | Both at once | `Send Text` auto-interrupts the AI if it is speaking |

Text-driven example:

```
[Button OnClick]  ──►  Realtime Voice → Send Text(InputBox Text)
```

---

## 5. Blueprint Events

Select the component → Details → `Events` → click the green `+` next to each event.

| Event | Fires when | Params |
|---|---|---|
| `On Session Started` | Session established | — |
| `On Session Finished` | Session ended (Stop or server disconnect) | — |
| `On Error` | An error occurs | `Code` (int, <0 client / >0 server), `Message` |
| `On Asr Text` | Streaming ASR — **accumulated full text** each fire (UI-friendly) | `Text` |
| `On Assistant Text` | Streaming reply — **accumulated full text** each fire (UI-friendly) | `Text` |
| `On Asr Final` | User utterance is final (good for chat history) | `Text` |
| `On Assistant Final` | Assistant's full turn complete (good for chat history) | `Text` |
| `On Assistant Speech Start` | AI starts speaking (TTS begins) | — |
| `On Assistant Speech End` | AI finished a single sentence (NOT the whole turn) | — |
| `On User Interrupt` | Server detects user barge-in | — |
| `On Tts Audio Started` | TTS audio stream starts (first chunk of the turn) | `SampleRate`, `NumChannels` |
| `On Tts Audio Chunk` | One TTS audio chunk (int16 LE, interleaved) | `Pcm16Bytes`, `SampleRate`, `NumChannels` |
| `On Tts Audio Finished` | TTS stream ENDS (full turn done — not per-sentence) | — |

> `On Asr Text` / `On Assistant Text` give the **whole accumulated string** each time, so you can pipe them straight into `SetText` without manually concatenating deltas.

Common debug bindings:

```
On Asr Text       (Text) ──► Print String  "User: {Text}"
On Assistant Text (Text) ──► Print String  "AI:   {Text}"
On Error   (Code, Message) ──► Print String  "ERR {Code}: {Message}"
```

---

## 6. Blueprint Functions

### Session

- `Start Session()` — connect WebSocket, start session, optionally open mic
- `Stop Session()` — finish session, close WebSocket, stop mic
- `Is Session Active()` → bool
- `Get Current Asr Text()` → the user's in-progress transcript (accumulated)
- `Get Current Assistant Text()` → the AI's in-progress reply (accumulated)

### Talking to the AI

- `Send Text(Content)` — send text as user input; auto barge-in if the AI is speaking
- `Say Hello(Greeting)` — make the AI greet first
- `Interrupt Speaking()` — immediately silence the AI (clears local TTS queue, broadcasts `On Tts Audio Finished`)
- `Send Tts Text(Content)` — make Doubao TTS speak the given text directly, bypassing Doubao's own LLM (used to vocalize an external LLM reply; must be called after ASR ends)

### Microphone

- `Start Microphone()` / `Stop Microphone()`
- `Set Mic Muted(bMuted)` — stop uploading audio without closing the capture stream

### LLM provider (runtime switchable)

- `Set Llm Provider(NewProvider, bClearDeepSeekHistory = true)`
- `Get Llm Provider()` → `Doubao` / `DeepSeek`
- `Clear DeepSeek History()` — clear the DeepSeek conversation context

---

## 7. Parameter Reference

### 7.1 Required (`Config → 1 Required`)

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `App Id` | String | — | Volcengine App ID. Used for ASR + TTS in **both** LLM modes. **Required.** |
| `Access Key` | String | — | Volcengine Access Key. **Required.** |
| `LLM Provider` | enum | `Doubao` | Which LLM produces the reply text. `Doubao` = all-in-one, lowest latency. `DeepSeek` = Doubao ASR + external HTTP LLM + Doubao TTS (~500ms extra). Audio always stays on Doubao. |

### 7.2 Voice (`Config → 2 Voice`)

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `Speaker` | enum | `ZhMaleYunzhou` | TTS voice. Built-ins: vv (female), Xiaohe (female), Yunzhou (male), Xiaotian (male), or `Custom`. |
| `Custom Speaker ID` | String | — | Only used when `Speaker = Custom` (`S_xxx` or `ICL_xxx`). |

### 7.3 Persona (`Config → 3 Persona`) — shared by both LLMs

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `System Prompt` | String (multiline) | a friendly assistant persona | Describes who the AI is, personality, and style. Used by **both** Doubao and DeepSeek. |
| `Bot Name` | String | `豆包` | AI's self-name. **Doubao only.** |
| `Speaking Style` | String | concise, natural | Speaking-style hint. **Doubao only** — for DeepSeek, put style cues in the System Prompt instead. |

### 7.4 DeepSeek (`Config → 4 DeepSeek`) — visible only when `LLM Provider = DeepSeek`

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `API Key` | String | — | DeepSeek API key (`sk-...`). |
| `Model` | String | `deepseek-chat` | Model id. |
| `Endpoint` | String | `https://api.deepseek.com/chat/completions` | OpenAI-compatible endpoint. Swap for Ollama / OpenAI / Together, etc. |
| `Max History Turns` | int | `10` | How many conversation turns to keep (0–30). |
| `Max Tokens` | int | `256` | Max tokens per reply (32–4096). |
| `Temperature` | float | `0.7` | 0 = deterministic, 1 = natural, 1.3 = creative (0–2). |

### 7.5 ASR / Recognition (`Config → 5 ASR`)

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `Input Mode` | enum | `Audio` | `Audio` = mic, `Text` = `Send Text`, `Audio + Text` = both. |
| `ASR End Smooth Window (ms)` | int | `600` | Silence duration before the user is treated as "done". 600 = snappy, 1500 = patient (200–3000). |
| `Recv Timeout (s)` | int | `10` | Session idle timeout. Raise to ~60 for text-only mode (10–120). |

### 7.6 Advanced (`Config → 6 Advanced`) — usually leave as-is

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `City` | String | `北京` | Location context. |
| `TTS End Gap Timeout (s)` | float | `2.5` | Safety net: force end-of-turn if TTS chunks stop arriving. 0 = off (0–10). |
| `Resource ID` | String | `volc.speech.dialog` | Keep default. |
| `App Key` | String | `PlgvMymc7f3tQnJ6` | Public default — keep as-is. |
| `WebSocket URL` | String | Doubao endpoint | The Doubao realtime WebSocket endpoint. |

### 7.7 Component Behavior & Audio Output

| Parameter | Category | Default | Meaning |
|---|---|---|---|
| `Auto Start On Begin Play` | Behavior | `true` | Auto `Start Session` on BeginPlay and `Stop Session` on EndPlay. No wiring needed. |
| `Auto Start Microphone` | Behavior | `true` | Auto-open the mic when the session starts (only when Input Mode includes audio). |
| `Auto Say Hello` | Behavior | `false` | AI greets first when the session starts. |
| `Output Volume` | Audio Output | `1.0` | TTS playback volume (0–2). |
| `External Audio Component (3D)` | Audio Output | none | Optional `AudioComponent` for 3D spatial TTS. Empty = 2D playback. |
| `TTS End Gap Timeout (s)` | Dialog | `2.5` | Component-level safety net for a missed end-of-turn signal. 0 = off (0–10). |

---

## 8. 3D Spatial Audio

By default TTS plays as a 2D sound. For 3D / attenuation:

1. Add a separate `Audio Component` to your Actor (any/empty sound).
2. Drag it into `Realtime Voice → Details → External Audio Component (3D)`.

The AI voice now plays through that component, so attenuation and spatialization apply.

---

## 9. UMG Chat Widget

The plugin ships a chat UI base class so you don't have to wire events by hand.

1. **New → Widget Blueprint**, parent class = `Realtime Voice Chat Widget`.
2. In the Designer, add any of these named widgets (all optional):
   - `TextBlock` named `CurrentUserText` — live user transcript
   - `TextBlock` named `CurrentAssistantText` — live AI reply
   - `TextBlock` named `StatusText` — "Listening..." / "Speaking..." / "Idle"
   - `ScrollBox` named `HistoryScrollBox` — chat history
3. In your Actor BP: `Create Widget` → `Add to Viewport` → `Bind To Voice Component(your RealtimeVoice component)`.

| Widget API | Purpose |
|---|---|
| `Bind To Voice Component(Voice)` | Start live updates from a component |
| `Unbind From Voice Component()` | Stop updates |
| `Clear History()` | Empty the history container |
| `Append History Line(Speaker, Message, Color)` | Manually add a line |

| Style parameter | Default | Meaning |
|---|---|---|
| `User Speaker Color` | light blue | Color of the "User" label |
| `Assistant Speaker Color` | light green | Color of the "AI" label |
| `History Item Padding Y` | `6.0` | Vertical spacing between messages (px) |
| `Status Listening` / `Status Speaking` / `Status Idle` | 🎤/💬/Idle | Text shown in `StatusText` per state |

Widget events `On User Message Complete` and `On Assistant Message Complete` (both give `Speaker`, `Message`) fire when a turn is finalized — handy for translation or logging.

---

## 10. MetaHuman Lip-Sync Integration

Drive a MetaHuman face from the AI's voice using `MetaHumanAudioToFaceRuntime`:

1. Add a **MetaHuman Audio To Face Component** to your MetaHuman Actor and set its Face target.
2. On that component, **disable `Auto Play Audio`** — RealtimeVoice plays the sound itself.
3. Wire these three RealtimeVoice events to the MetaHuman component:

```
On Tts Audio Started (SampleRate, NumChannels) ──► MetaHuman → Begin Audio Stream(SampleRate, NumChannels)
On Tts Audio Chunk   (Pcm16Bytes)              ──► MetaHuman → Feed Audio Stream(Pcm16Bytes)
On Tts Audio Finished                          ──► MetaHuman → End Audio Stream()
```

The TTS stream is `24000 Hz`, mono, int16 little-endian — exactly what `Begin Audio Stream` expects by default.

---

## 11. Troubleshooting

| Symptom | Fix |
|---|---|
| `On Error(-1, "AppId not set")` | Fill `Config → App Id` / `Access Key` (Step 2). |
| `On Error(-2, ...)` | Bad key or no network. |
| Connects but no sound | Mic not authorized, or not the default device. |
| Has text but no sound | Editor muted on focus loss → Editor Preferences → "Mute Audio When Out Of Focus" = OFF. |
| Responds too slowly | Lower `Config → ASR End Smooth Window (ms)` toward 600. |
| DeepSeek not replying | Check `API Key`, `Endpoint`, and network; verify `LLM Provider = DeepSeek`. |

---

## 12. Related Docs

- `Docs/BlueprintGuide.md` (bilingual quick reference)
- `Docs/UMG.md` (chat widget details)
- `Docs/MetaHumanIntegration.md` (lip-sync wiring)
- `Docs/CppGuide.md` (C++ usage)

---

## 13. Suggested GitHub Wiki Page Split

- `Home` (condensed overview)
- `Blueprint Quick Start`
- `Parameter Reference`
- `UMG Chat Widget`
- `MetaHuman Integration`
- `Troubleshooting`
