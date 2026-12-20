# Antoine-Thomas/UH-Universal-Harness

⭐ 23 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Antoine-Thomas/UH-Universal-Harness) · 个人维护

**本地优先的桌面 agent harness：对话、记忆图与工具执行**

本地运行的 Python agent harness，包含 agent 循环（run_turn 执行工具并回填结果）、会话持久化（SQLite 全文检索）、记忆图、遥测与备份，可通过 `uh web` 启动三栏式本地驾驶舱（绑定 127.0.0.1）。可选后端 UHB 提供多 provider 路由、审批门（单次 nonce 与文件状态哈希校验）和 RAG 二脑。权限模式（chat/dev/review/observe）与工作区写入限制内建安全机制。通过 pip 或源码安装，需 Python 3.10+，运行时依赖仅 httpx。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- run_turn agent 循环：执行模型请求的工具并在硬性 max_iterations 预算内回填结果
- MCP 客户端：经 stdio 挂载外部服务器，工具进入循环并带每服务器 allowlist
- UHB 审批机制：单次 nonce 覆盖动作与目标文件 SHA-256 状态，状态变更即拒绝
- 自修复命令 uh fix：生成 diff、git apply --check 验证、失败即回滚

## 适用场景

- 在桌面本地运行带工具调用的 agent 对话，无需先注册账号或填 API key
- 用 Ollama 本地模型处理笔记文件夹等本地任务
- 为危险操作配置带 nonce 与文件状态校验的审批流
- 通过 MCP 协议接入外部工具服务器

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: A local-first agent harness for your desktop: a conversation with tools, a cockpit in its own
> L28: - **A real agent loop, not a chat wrapper.** `run_turn` executes the tools the model asks for,
> L21: |**UH** — `uh-harness`|The harness: agent loop, tools, memory, sessions, cockpit, CLI|Python ≥ 3.10|

## 星数曲线

```mermaid
xychart-beta
    title "Antoine-Thomas/UH-Universal-Harness 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-15", "2026-12-20"]
    y-axis "stars" 20 --> 24
    line [22, 21, 23, 23]
```

2026-11-21 22 → 2026-12-20 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f06748c3804a` · [字段定义](../../DATASET.md)*
