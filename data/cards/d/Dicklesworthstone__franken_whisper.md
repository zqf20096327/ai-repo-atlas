# Dicklesworthstone/franken_whisper

⭐ 100 · Rust · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Dicklesworthstone/franken_whisper) · 个人维护

**面向 agent 的 Rust ASR 编排栈：统一接口调用多 Whisper 后端**

单一 Rust 二进制，将 whisper.cpp、insanely-fast-whisper、whisper-diarization 等 Whisper 后端封装在统一的 agent-first 接口之后，并自带纯 Rust 进程内 Whisper 引擎与 Sortformer 说话人分离模型。robot 模式按 v1.1.0 schema 输出 NDJSON 流式事件，auto 后端走贝叶斯路由（Beta 后验 + 损失矩阵），每次转写持久化到 SQLite，支持协作取消与 JSONL 重放。面向需要结构化、流式、机器可读输出的 LLM agent 与自动化流水线；CPU 为主，macOS 自动启用 Metal。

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

- 进程内纯 Rust Whisper 引擎（FrankenTorch CPU 内核，无 FFI/Python/子进程）
- 贝叶斯自适应后端路由：显式损失矩阵与 Beta 后验校准
- 实时 NDJSON 流式输出（schema v1.1.0）与 13 个 FW-* 结构化错误码
- SQLite 运行历史、JSONL 重放包与协作式取消

## 适用场景

- 让 LLM agent 通过结构化 JSON 流式接口调用语音转写
- 会议录音转写并做最多四路说话人分离
- 替代脚本编排多个 Whisper 后端的碎片化流水线
- 浏览器本地 WASM 转写与说话人标注

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  franken_whisper — agent-first Rust ASR orchestration stack
> L102: `franken_whisper` is a single Rust binary that wraps every major Whisper backend behind a unified, agent-first int
> L107: - **Real-time NDJSON streaming.** Every pipeline stage emits sequenced, timestamped events on stable schema `v1.1.

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/franken_whisper 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-09", "2026-12-16", "2026-12-20"]
    y-axis "stars" 97 --> 101
    line [98, 99, 100, 100]
```

2026-11-21 98 → 2026-12-20 100（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `0caf69630d77` · [字段定义](../../DATASET.md)*
