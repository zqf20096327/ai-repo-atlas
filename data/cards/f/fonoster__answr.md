# fonoster/answr

⭐ 58 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/fonoster/answr) · [官网](https://fonoster.com) · 组织维护

**语音 AI Agent 的预编译器与运行时：通话前生成答案**

面向语音 AI Agent 的 Ahead-of-Time 编译与运行工具：编译阶段将 YAML 形式的 prompt、首条消息、工具与评测转成单个 .answr 文件，预生成可能的回复录音；通话时由本地小模型判断来电者意图并播放对应录音，仅在对话超出规划范围时调用实时 LLM。运行时提供 OpenAI 风格的 Chat Completions 与 Realtime API，内置评测命令（answr eval）与脚本化模型的测试替身（answr-fake）。以二进制发布，当前为实验阶段，格式与命令可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 编译阶段预生成回复录音，通话时本地小模型做意图匹配，实时 LLM 仅兜底
- YAML 定义 Agent（prompt、首条消息、工具、评测），编译为单个 .answr 文件
- 运行时提供 OpenAI 风格 Chat Completions 与 Realtime API
- 内置 answr eval 脚本化通话评测与 answr-fake 免费测试引擎

## 适用场景

- 为诊所前台等场景搭建预规划回复的语音 Agent
- 将语音 Agent 以 OpenAI 兼容 API 接入自有应用并由应用执行工具
- 用脚本化模型快速免费地测试语音 Agent

## 场景标签

`语音 Agent` `模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: Answr: Ahead-of-Time compiler and runtime for Voice AI agents. The LLM and the voice do their work before the call. 
> L95: - **A server that fits your stack**, with OpenAI-style APIs: Chat Completions for text, and Realtime for speech.
> L108: - **The compiler** runs once, before the call. It turns your prompt and tools into one `.answr` file: what callers

## 星数曲线

```mermaid
xychart-beta
    title "fonoster/answr 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 8 --> 62
    line [12, 14, 37, 53, 57, 58]
```

2026-12-26 12 → 2027-01-01 58（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0ea346a1a5a6` · [字段定义](../../DATASET.md)*
