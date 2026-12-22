# Dicklesworthstone/franken_whisper

⭐ 100 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Dicklesworthstone/franken_whisper) · 个人维护

**给 Agent 用的 Rust 统一 Whisper 转写栈：纯 Rust 引擎+多后端路由**

单个 Rust 二进制的语音识别编排栈，内置无 FFI、无 Python、无子进程的纯 Rust Whisper 推理引擎（基于 FrankenTorch CPU 内核），并统一封装 whisper.cpp 等后端。核心机制包括：自适应贝叶斯后端路由（Beta 后验+损失矩阵+误校准回退）、NDJSON 实时流式输出（schema v1.1.0）、DTW 词级时间戳、Sortformer 说话人分离（最多四声道，开发未认证状态）、SQLite 运行历史与崩溃可恢复、协作式取消。提供一键安装脚本、Linux/macOS/WSL 预编译二进制与浏览器 WASM 版。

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

- 纯 Rust 进程内 Whisper 引擎，支持 MP3/AAC/FLAC/WAV/OGG/ALAC 进程内解码
- 自适应贝叶斯后端路由与 13 个精确 FW-* 机器可读错误码
- NDJSON 流式输出与 SQLite 持久化运行历史、JSONL 导出/回放
- Rust 原生 Sortformer 说话人分离（默认）与显式 ECAPA 模式

## 适用场景

- 让 LLM Agent 以结构化 JSON 流调用语音转写与说话人分离
- 批量转录会议录音并保留可回放的运行历史
- 在浏览器本地运行 WASM 转写与说话人归属流水线

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  franken_whisper — agent-first Rust ASR orchestration stack
> L104: - **A real in-process Whisper engine, in pure Rust.** ggml model parsing, log-mel frontend, encoder/decoder transf
> L106: - **Adaptive Bayesian backend routing.** Each `auto` request runs a formal decision contract with an explicit loss

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/franken_whisper 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-09", "2026-12-16", "2026-12-22"]
    y-axis "stars" 97 --> 101
    line [98, 99, 100, 100]
```

2026-11-23 98 → 2026-12-22 100（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `3b052899387e` · [字段定义](../../DATASET.md)*
