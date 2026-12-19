# Dicklesworthstone/franken_whisper

⭐ 100 · Rust · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/Dicklesworthstone/franken_whisper) · 个人维护

**面向 LLM Agent 的 Rust 统一 Whisper 语音识别编排栈**

单一 Rust 二进制的 ASR 编排栈：内置纯 Rust 进程内 Whisper 引擎（无 FFI/Python/子进程），通过贝叶斯自适应路由在 whisper.cpp、insanely-fast-whisper 与内置引擎间选择后端，默认使用 Rust 原生 Sortformer 做说话人分离。所有 robot 模式命令输出带 schema 版本的 NDJSON 流式事件与 13 种 FW-* 结构化错误码，运行历史持久化到 SQLite 并支持 JSONL 回放。面向需要机器可读输出的 LLM agent 场景，也提供浏览器 WebAssembly 转录页面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 进程内 Whisper 引擎，ggml 模型解析与 DTW 词级时间戳
- 自适应贝叶斯后端路由（Beta 后验 + 损失矩阵 + 确定性回退）
- NDJSON 流式事件（schema v1.1.0）与 13 种结构化错误码
- SQLite 运行历史、JSONL 回放包与协作式取消

## 适用场景

- 让 LLM agent 通过 robot 模式调用结构化转录服务
- 会议录音转录并同时做说话人分离
- 浏览器内本地运行的 WASM 转录与说话人标注

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L104: - **A real in-process Whisper engine, in pure Rust.** ggml model parsing, log-mel frontend, encoder/decoder transf
> L107: - **Real-time NDJSON streaming.** Every pipeline stage emits sequenced, timestamped events on stable schema `v1.1.

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/franken_whisper 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-09", "2026-12-16", "2026-12-19"]
    y-axis "stars" 97 --> 101
    line [98, 99, 100, 100]
```

2026-11-20 98 → 2026-12-19 100（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a74924831071` · [字段定义](../../DATASET.md)*
