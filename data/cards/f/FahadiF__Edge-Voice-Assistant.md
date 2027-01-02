# FahadiF/Edge-Voice-Assistant

⭐ 76 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/FahadiF/Edge-Voice-Assistant) · [官网](https://github.com/FahadiF/Edge-Voice-Assistant/releases) · 个人维护

**本地离线运行的语音对话助手，语音与模型不出本机**

完全本地运行的语音助手：语音识别（faster-whisper）、语言模型（Qwen3.5，llama.cpp）、语音合成（Kokoro）均在本地执行，模型下载后可断网使用。以 turn-epoch 架构实现 40 ms 可打断（barge-in），生成、合成与播放流水线重叠运行以缩短首音频延迟。提供 CLI、浏览器、React Web UI 与桌面应用四种客户端，REST/WebSocket API，SQLite 会话持久化与语义回忆。当前为 alpha 版，不支持 macOS，合成仅跑 CPU，无联网/工具/文件能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 40 ms 检测到静音的可打断对话，各阶段可中途取消
- 全本地栈：Silero VAD、faster-whisper、Qwen3.5、Kokoro、all-MiniLM 均可经 registry 替换
- 按 VRAM 分三档硬件配置（12GB/6GB/CPU-only），首次运行引导式安装
- 四类客户端共享同一引擎与 REST/WebSocket API

## 适用场景

- 不想让语音数据离开本机的隐私敏感用户
- 断网环境下运行完整本地对话栈
- 开发者实验本地 LLM、TTS 与 VAD 的模块化架构

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L11: Talk to EVA and it listens, thinks, and answers out loud — with no cloud service involved.
> L12: Speech recognition, the language model, and speech synthesis all run locally. Once the
> L129: |Language model|Qwen3.5-4B-Instruct Q4_K_M|llama.cpp|

## 星数曲线

```mermaid
xychart-beta
    title "FahadiF/Edge-Voice-Assistant 星数(近 16 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 82
    line [11, 51, 56, 58, 65, 68, 70, 72, 71, 72, 73, 75, 76, 75, 76, 76]
```

2026-12-07 11 → 2027-01-02 76（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `17a3fbabef8f` · [字段定义](../../DATASET.md)*
