# Dicklesworthstone/franken_whisper

⭐ 99 · Rust · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/Dicklesworthstone/franken_whisper) · 个人维护

**Agent-first Rust 语音识别栈：统一接口运行多 Whisper 后端并产出转录**

单一 Rust 二进制，内置纯 Rust 进程内 Whisper 引擎（无 FFI/Python/子进程），并以自适应贝叶斯路由在 whisper.cpp、insanely-fast-whisper 与 diarization 后端间调度。面向 LLM Agent 提供机器人模式接口：每条命令在 stdout 输出带 schema 版本的 NDJSON 事件，语法错误与运行失败以 13 个 FW-* 错误码结构化返回；每次转录持久化到 SQLite，支持崩溃后 JSONL 重放。模型包经 SHA-256 校验后进入用户缓存，浏览器端另有 WebAssembly 本地转录页面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进程内纯 Rust Whisper 引擎，内置 ggml 解析、DTW 词级时间戳与 Rust 版 Sortformer 说话人分离
- auto 请求按带损失矩阵与 Beta 后验的贝叶斯决策契约选择后端
- 机器人模式输出 schema v1.1.0 的 NDJSON 流式事件与结构化错误码
- MP3/AAC/FLAC/WAV/OGG/ALAC 经 symphonia 进程内解码，ffmpeg 为视频回退

## 适用场景

- 让 LLM Agent 通过 NDJSON 流式接口调用语音转录
- 会议录音转录并做最多四路说话人分离
- 需要运行历史持久化与崩溃后重放的 ASR 流水线
- 浏览器本地运行的 WebAssembly 转录与说话人归属

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  franken_whisper — agent-first Rust ASR orchestration stack
> L10: **Agent-first Rust ASR stack with a real in-process pure-Rust Whisper engine (no FFI, no Python, no subprocess), ad
> L102: `franken_whisper` is a single Rust binary that wraps every major Whisper backend behind a unified, agent-first int
> L104: - **A real in-process Whisper engine, in pure Rust.** ggml model parsing, log-mel frontend, encoder/decoder transf

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/franken_whisper 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-18", "2026-12-09", "2026-12-10"]
    y-axis "stars" 95 --> 100
    line [96, 97, 98, 99, 99]
```

2026-11-11 96 → 2026-12-10 99（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `e829d7825b92` · [字段定义](../../DATASET.md)*
