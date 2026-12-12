# winstonkoh87/Athena-Public

⭐ 659 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/winstonkoh87/Athena-Public) · [官网](https://winstonkoh87.com/athena/) · 个人维护

**给 AI 编码助手加本地持久记忆与治理层的框架**

本地优先的 AI agent 状态管理层：将持久记忆、决策框架与治理机制以 Markdown 和 JSONL 文件形式存放在用户磁盘上，通过 /start、/end 等命令在不同 IDE 的 AI 助手间恢复与保存会话上下文。提供 Python SDK 与两个 MCP 服务器，包含混合检索（RRF 融合 + ONNX 重排）、记忆生命周期管理（TTL/污染隔离/遗忘）、量化决策引擎（MCDA/Kelly/蒙特卡洛）与 PreToolUse 治理钩子。以 pip 安装，另提供零代码的三文件入门方案供纯网页聊天使用。README 以「Epistemic Status」表逐项标注机制的实现程度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Git 可追踪的 Markdown/SQLite 记忆存储，可跨 Claude Code、Antigravity、Cursor、Gemini CLI、VS Code 移动
- 三档运行模式（Sniper/MinMax/MaxMax）按 token 预算与检索策略分级
- 量化决策与校准引擎：MCDA、1/3 Kelly、蒙特卡洛、Brier 校准，输出 SHA-256 凭据
- fail-closed 治理钩子拦截破坏性命令、密钥泄露与污染记忆写入

## 适用场景

- 在 IDE 的 AI 助手会话间恢复任务上下文与不变量，避免重复撰写背景 prompt
- 用本地混合检索管理个人知识库与项目记忆
- 对高风险决策做量化筛查与对抗推演并留存可审计凭据
- 给 agent 工具调用加安全护栏（拦截 rm -rf/force-push 等）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Local-first memory, decision engine, and governance harness for AI agents — portable across any IDE.**
> L34: Athena moves the **memory, problem-framing, and decision layer to your machine**: plain Markdown and JSONL ledgers 
> L81: Athena is not just a prompt pack — it ships executable Python engines and two Model Context Protocol (MCP) servers 

## 星数曲线

```mermaid
xychart-beta
    title "winstonkoh87/Athena-Public 星数(近 15 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 619 --> 662
    line [622, 624, 627, 630, 648, 649, 652, 654, 655, 656, 658, 659, 658, 657, 659]
```

2026-11-13 622 → 2026-12-12 659（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8a0b93a3b0ea` · [字段定义](../../DATASET.md)*
