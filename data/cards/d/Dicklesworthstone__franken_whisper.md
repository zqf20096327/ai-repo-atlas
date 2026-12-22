# Dicklesworthstone/franken_whisper

⭐ 100 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Dicklesworthstone/franken_whisper) · 个人维护

**面向 Agent 的 Rust 语音识别栈：统一 Whisper 多后端并自带推理引擎**

单一 Rust 二进制，自带纯 Rust 进程内 Whisper 引擎（ggml 解析、FrankenTorch CPU 内核、DTW 词级时间戳），无 FFI/Python/子进程；同时可在 whisper.cpp、insanely-fast-whisper 与说话人分离后端间做贝叶斯自适应路由。接口以 robot 模式为主，输出带 schema 版本的 NDJSON 流式事件与 13 个固定错误码；每次转写持久化到 SQLite 并支持 JSONL 重放；MP3/AAC/FLAC 等常见格式进程内解码，浏览器端提供 WebAssembly 本地转写页面。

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

- 纯 Rust 进程内 Whisper 引擎与 Sortformer 说话人分离（最多四路说话人）
- auto 请求按带损失矩阵与 Beta 后验的贝叶斯契约路由后端
- NDJSON 流式输出、固定 FW-* 错误码、SQLite 运行历史与重放包
- site/ 内置浏览器 WebAssembly 转写与说话人标注流水线

## 适用场景

- 给 LLM Agent 提供结构化、可流式解析的语音转写接口
- 会议录音转写并标注说话人
- 在同一 CLI 内按负载自动选择 CPU/GPU 批处理等不同 Whisper 后端
- 需要可复现确定性转写输出的批处理流水线

## 场景标签

`语音识别` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L3:  franken_whisper — agent-first Rust ASR orchestration stack
> L104: - **A real in-process Whisper engine, in pure Rust.** ggml model parsing, log-mel frontend, encoder/decoder transf
> L150: The primary interface is `robot`. Every command in robot mode emits sequenced, timestamped NDJSON on stdout with s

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `95fb2a20d33c` · [字段定义](../../DATASET.md)*
