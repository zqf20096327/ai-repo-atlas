# Dicklesworthstone/franken_whisper

⭐ 100 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Dicklesworthstone/franken_whisper) · 个人维护

**给 agent 用的纯 Rust Whisper 转写栈：统一接口+多后端路由**

单一 Rust 二进制的语音转写编排栈：内置无 FFI、无 Python、无子进程的进程内纯 Rust Whisper 引擎（基于 FrankenTorch CPU 内核），默认带 Rust 版 Sortformer 说话人分离（最多四路），并通过贝叶斯损失矩阵在 whisper.cpp、insanely-fast-whisper 等后端间自适应路由。所有 robot 模式命令输出带时序的 NDJSON 事件（schema v1.1.0），错误以 13 个 FW-* 代码表达，每次运行持久化到 SQLite，支持协作取消与 TTY 音频传输。提供 shell 一行安装与预编译二进制（Linux/macOS/WSL），浏览器端另有 WebAssembly 转写页面。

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

- 进程内纯 Rust Whisper 引擎，ggml 模型直接转写
- 自适应贝叶斯后端路由（Beta 后验+Brier 校准）
- 实时 NDJSON 流式输出与 SQLite 运行历史
- 内置 Sortformer 说话人分离与 DTW 词级时间戳

## 适用场景

- 让 LLM agent 通过结构化 JSON 流调用语音转写
- 会议录音转写并标注说话人
- 无 Python 环境下部署本地语音识别
- SSH/TTY 场景下远程传输音频并取回转写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  franken_whisper — agent-first Rust ASR orchestration stack
> L102: `franken_whisper` is a single Rust binary that wraps every major Whisper backend behind a unified, agent-first int
> L104: - **A real in-process Whisper engine, in pure Rust.** ggml model parsing, log-mel frontend, encoder/decoder transf

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/franken_whisper 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-16", "2026-12-23"]
    y-axis "stars" 97 --> 101
    line [98, 99, 100, 100]
```

2026-11-24 98 → 2026-12-23 100（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `c409e878f81a` · [字段定义](../../DATASET.md)*
