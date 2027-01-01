# wachawo/text-to-speech

⭐ 38 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wachawo/text-to-speech) · 个人维护

**多 TTS 引擎统一接口：CLI/Python API/HTTP 服务与 Web UI**

将 gTTS、pyttsx3、Piper、Silero、Kokoro、Coqui XTTS、Bark、Qwen3-TTS 等语音合成引擎封装为统一接口，通过 ttsgen CLI、libs.api Python 模块或 HTTP 服务器调用；全部引擎（除 gTTS）可本地离线运行，coquitts/qwentts/barktts 支持音色克隆。服务器提供 REST 与 OpenAI 兼容端点、流式合成、历史记录、Prometheus 指标、Bearer 令牌鉴权，Docker 部署含 nginx 托管的 Web UI（Studio/Voices/Models 三个页面）。引擎与模型按需单独安装；非 WAV 输出格式依赖 ffmpeg 转码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 CLI（ttsgen）、Python API 与 HTTP 服务访问 8 个 TTS 引擎
- OpenAI 兼容 /v1/audio/speech 端点，可接 Open WebUI、SillyTavern、Home Assistant
- coquitts 音色克隆：上传/录制 WAV 样本，Web UI 管理
- 引擎并发池、队列、请求 ID 与 Prometheus 指标等服务器可观测机制

## 适用场景

- 在局域网自建 TTS 服务器供多台设备调用
- 为 Home Assistant、SillyTavern 等通过 OpenAI 兼容接口提供本地语音合成
- 用同一段 CLI 命令或代码在不同引擎间切换而不改代码
- 上传声音样本做离线音色克隆

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L11: `text-to-speech` lets you work with several speech-synthesis engines through one interface. You can start with onli
> L15: * **One way to work with different engines.** Pick the engine you need and call it through the CLI (`ttsgen`), the 
> L17: * **A ready-to-use HTTP server is included.** `ttssrv` loads the model at startup and serves requests from other ma

## 星数曲线

```mermaid
xychart-beta
    title "wachawo/text-to-speech 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-12-16 37 → 2027-01-01 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5cef55eaf500` · [字段定义](../../DATASET.md)*
