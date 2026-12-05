# Dicklesworthstone/franken_whisper

⭐ 98 · Rust · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/Dicklesworthstone/franken_whisper) · 个人维护

**面向 Agent 的 Rust ASR 统一编排栈：内置纯 Rust Whisper 引擎与统一 JSON 接口**

单个 Rust 二进制，统一封装多个 Whisper 后端并自带进程内纯 Rust Whisper 引擎（无 FFI、无 Python、无子进程）。核心机制：跨 whisper.cpp/insanely-fast-whisper/说话人分离后端的自适应贝叶斯路由、schema v1.1.0 的实时 NDJSON 流式事件、DTW 词级时间戳、SQLite 运行历史与可重放包、13 个精确 FW-* 错误码、协作式取消。默认内置 Rust Sortformer 说话人分离（上限 4 人，标注为 development-uncertified）。提供 curl 安装脚本、预编译二进制及本地 WASM 浏览器转写页面。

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

- 进程内纯 Rust Whisper 引擎与 FrankenTorch CPU 内核，无 FFI/Python/子进程
- 自适应贝叶斯后端路由：Beta 后验、Brier 校准评分与确定性回退
- Agent-first robot 接口：全命令输出带 schema 版本的 NDJSON 流式事件
- SQLite 持久化运行历史、重放包与 JSONL 导出/导入

## 适用场景

- 让 LLM Agent 通过结构化 JSON 流调用语音转写并可靠解析错误
- 长会议录音转写并附说话人分离与词级时间戳
- 需要崩溃后仍保留转写历史与事件日志的批处理流水线

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L10: **Agent-first Rust ASR stack with a real in-process pure-Rust Whisper engine (no FFI, no Python, no subprocess), ad
> L102: `franken_whisper` is a single Rust binary that wraps every major Whisper backend behind a unified, agent-first int
> L107: - **Real-time NDJSON streaming.** Every pipeline stage emits sequenced, timestamped events on stable schema `v1.1.

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/franken_whisper 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-18", "2026-12-05"]
    y-axis "stars" 92 --> 99
    line [93, 94, 95, 96, 97, 98, 98]
```

2026-11-02 93 → 2026-12-05 98（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `956b3d635aee` · [字段定义](../../DATASET.md)*
