# Dicklesworthstone/franken_whisper

⭐ 101 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Dicklesworthstone/franken_whisper) · 个人维护

**为 LLM Agent 提供结构化流式输出的统一 Rust 语音转写栈**

单一 Rust 二进制，内置纯 Rust 进程内 Whisper 引擎（无 FFI、无 Python、无子进程），并通过自适应贝叶斯路由调度 whisper.cpp / insanely-fast-whisper 等后端，输出 schema v1.1.0 的 NDJSON 流式事件与 DTW 词级时间戳。每次转写持久化到 SQLite 运行历史，错误以 13 个 FW-* 代码机器可读返回；原生 Sortformer 说话人分离默认启用。主要接口为 robot 模式，面向 Agent 工作流；提供预编译二进制、浏览器 WASM 演示与一键安装脚本。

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

- 纯 Rust 进程内 Whisper 引擎，ggml 模型就地转写
- 贝叶斯后端路由：Beta 后验 + loss matrix + 校准回退
- NDJSON 流式事件与 13 个精确 FW-* 错误码
- SQLite 运行历史与 JSONL 导出，崩溃后可恢复

## 适用场景

- 让 LLM Agent 通过结构化 JSON 流调用语音转写
- 会议录音转写并做说话人分离
- 多后端 ASR 部署时自动选择转写后端

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L10: **Agent-first Rust ASR stack with a real in-process pure-Rust Whisper engine (no FFI, no Python, no subprocess), ad
> L102: `franken_whisper` is a single Rust binary that wraps every major Whisper backend behind a unified, agent-first int
> L107: - **Real-time NDJSON streaming.** Every pipeline stage emits sequenced, timestamped events on stable schema `v1.1.

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/franken_whisper 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 97 --> 102
    line [98, 99, 100, 101, 101]
```

2026-11-27 98 → 2026-12-26 101（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `5697fc148fb8` · [字段定义](../../DATASET.md)*
