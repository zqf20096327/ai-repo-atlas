# Hejunlong27/AIAuditOx

⭐ 6 · TypeScript · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/Hejunlong27/AIAuditOx) · [官网](https://aiauditox.l.cd/) · 个人维护 · 中文 README

**面向审计项目组的本地 AI 审计工作台与技能包**

审小牛 AIAuditOx 把审计程序逻辑拆为 Skill、确定性工具、Audit Runtime 与 Trace Ledger 四层，覆盖引导审计、对话审计、底稿生成、证据与修订留痕等流程。内置技能中心可搜索安装 SKILL.md 技能；本地模型页检测硬件、配置 Ollama 或 OpenAI 兼容地址并接入本地网关。提供 8 个 MCP 工具供其他 Agent 复用。Windows 有便携版/安装版，源码运行需 Node.js、pnpm 及旧版 Python Runtime。采用非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 31 个审计技能包与 SKILL.md 技能中心的搜索、安装、卸载
- append-only JSONL Trace Ledger 与含 SHA-256 的底稿留痕
- 本地模型接入：Ollama 配置、GGUF 导入、OpenAI 兼容网关
- 8 个 MCP 工具供外部 Agent 调用审计能力

## 适用场景

- 在本地工作区走完审计计划到复核包的流程
- 让其他 Agent 通过 MCP 读取项目、生成底稿
- 在无外网环境下用本地模型处理审计任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: 审小牛 AIAuditOx HARNESS 是一套面向审计项目组的本地 AI Audit Harness。它把审计程序逻辑、确定性执行工具、项目数据库、证据链和复核留痕组织在同一个工作区中，既能作为审计人员的工作台，也能作为其他 A
> L36: - 引导审计：报表与账套资料 → 审计计划 → 重要性 → 审计程序 → 穿行与控制测试 → 实质性底稿 → 资料缺口 → 复核包。
> L89: 默认入口：

## 星数曲线

```mermaid
xychart-beta
    title "Hejunlong27/AIAuditOx 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-09"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-11-29 5 → 2026-12-09 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `aca8134b2724` · [字段定义](../../DATASET.md)*
