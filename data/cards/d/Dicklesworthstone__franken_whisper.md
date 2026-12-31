# Dicklesworthstone/franken_whisper

⭐ 101 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Dicklesworthstone/franken_whisper) · [官网](https://franken-whisper.com) · 个人维护

**给 LLM agent 的统一 Whisper 语音转写编排栈，纯 Rust 单二进制**

面向 LLM agent 与脚本调用者的 ASR 编排工具：内置纯 Rust 进程内 Whisper 引擎（基于 FrankenTorch CPU 内核，无 FFI/Python/子进程），并以自适应贝叶斯路由在 whisper.cpp、insanely-fast-whisper 与 diarization 后端间选择；robot 模式输出带 schema 版本的 NDJSON 流式事件、13 个精确 FW-* 错误码，转写历史持久化到 SQLite 并支持 JSONL 导出，支持协作取消与 TTY 音频中继；另提供浏览器 WASM 转写页面与 Claude Code 等编码 agent 的配套 skill。默认路径含原生 Sortformer 说话人分离（标注为开发未认证）。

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

- 纯 Rust 进程内 Whisper 引擎 + DTW 词级时间戳，无 FFI/子进程
- 自适应贝叶斯后端路由（损失矩阵 + Beta 后验 + 校准）
- robot 模式全命令输出 NDJSON 事件流与 13 个结构化错误码
- SQLite 运行历史、JSONL 导出与协作式取消

## 适用场景

- 让 Claude Code 等编码 agent 通过 NDJSON 流式输出调用语音转写
- 在脚本/管道中以结构化 JSON 处理会议录音与说话人分离
- 需要在无 Python 依赖环境下本地运行转写推理

## 场景标签

`语音识别` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L3:  franken_whisper — agent-first Rust ASR orchestration stack
> L108: `franken_whisper` is a single Rust binary that wraps every major Whisper backend behind a unified, agent-first int
> L156: The primary interface is `robot`. Every command in robot mode emits sequenced, timestamped NDJSON on stdout with s

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/franken_whisper 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-16", "2026-12-25", "2026-12-31"]
    y-axis "stars" 97 --> 102
    line [98, 99, 100, 101, 101]
```

2026-12-01 98 → 2026-12-31 101（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `446d854a6b63` · [字段定义](../../DATASET.md)*
