# Vist233/Sakura

⭐ 23 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Vist233/Sakura) · [官网](https://sakura.zhangyvjing.com) · 个人维护 · 中文 README

**给开发者的可嵌入 TypeScript 编码 agent 框架**

Sakura 是一个可组合、可嵌入的 TypeScript 编码 agent harness：提供完整的 agent 循环、会话历史、上下文压缩、错误恢复与工具执行机制，开发者可替换或扩展工具、环境、执行策略来构建专属编码 agent。支持本地/SSH/Docker 执行环境、子 agent 继承插件、MCP stdio 客户端、review 与 redaction 策略插件。附带的终端产品 Sakura Code 通过 npm 全局安装。运行需 Node.js 22.18+，通过任意 OpenAI 风格 Chat Completions 端点接入模型，不读取 provider 环境变量或配置文件。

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

- 可组合插件架构：context/memory/limits/review/redaction/agents 等 11 个插件经八种钩子组装
- 本地、SSH、Docker 三种执行环境，子 agent 在运行时继承父级插件
- 会话文件追加写入，支持崩溃后从同一日志恢复与分支/分叉
- 作为 MCP stdio 客户端，工具可经 BM25 搜索或 code mode 调用

## 适用场景

- 在应用中嵌入专属编码 agent，只定义与默认行为的差异
- 搭建只读代码审查 agent 或远程服务器上运行的 agent
- 构建只有测试全部通过才算完成的自动修复 agent
- 需要会话持久化、崩溃恢复与子 agent 委派的开发工具链

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: Sakura is a composable, embeddable coding agent harness for TypeScript. Start with a complete agent, then define th
> L111: Products   Sakura Code · Infinity · evaluations
> L118: The kernel runs the agent loop: it reads the log, asks the model, runs tools and appends what happened, so a crash

## 星数曲线

```mermaid
xychart-beta
    title "Vist233/Sakura 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-27 23 → 2026-12-26 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7bb40ab5123d` · [字段定义](../../DATASET.md)*
