# blundergoat/goat-flow

⭐ 31 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/blundergoat/goat-flow) · [官网](https://goat-flow.com) · 个人维护

**为 AI 编码代理加装护栏与结构化工作流的本地工具与仪表盘**

面向 Claude Code、Codex、Antigravity、Copilot 四种编码代理的 harness 工具：审计项目代理配置、安装护栏与 deny hooks、提供带阶段与人工关卡的结构化 /goat-* 技能工作流，并通过学习循环将失败沉淀为跨会话经验。清单式注册表使同一套 harness 跨四个代理复用。提供本地仪表盘（8 类视图）与等价的 CLI 命令，支持 CI/脚本调用。需 Node.js 20.12+，默认无需 C++ 工具链，嵌入式终端需可选 node-pty。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 执行循环（READ→SCOPE→ACT→VERIFY）与自主分级强制约束
- 工具级 hooks 在执行前拦截破坏性命令与密钥路径访问
- manifest 注册表同一 harness 覆盖 Claude Code/Codex/Antigravity/Copilot
- 学习循环将已验证失败转为 lessons、footguns 与 decisions

## 适用场景

- 给团队的 AI 编码代理批量安装统一护栏并定期审计
- 让编码代理在结构化工作流中工作并在关键节点人工把关
- 在 CI 或脚本中对代理配置做通过/失败检查

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An AI coding agent harness and local dashboard for Claude Code, OpenAI Codex, Google Antigravity, and GitHub Copil
> L133: GOAT Flow's manifest-backed registry supports **Claude Code, Codex, Google Antigravity, and Copilot CLI**. Their i

## 星数曲线

```mermaid
xychart-beta
    title "blundergoat/goat-flow 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-27", "2026-12-28"]
    y-axis "stars" 30 --> 33
    line [32, 31, 31]
```

2026-11-29 32 → 2026-12-28 31（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `387f67c4e50f` · [字段定义](../../DATASET.md)*
