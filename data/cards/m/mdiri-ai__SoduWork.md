# mdiri-ai/SoduWork

⭐ 10,358 · JavaScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/mdiri-ai/SoduWork) · [官网](https://www.soduwork.ai) · 组织维护 · 中文 README

**自托管的团队多 agent 协作与验收平台**

面向团队的多 harness、多 agent 自托管工作平台：请求以验收标准为交付依据，由独立 AI 审查后由人签收；支持同一会话中途切换 harness（Pi/OpenCode/Qwen Code/Codex 等 7 种，经 ACP 协议接入），将验证过的对话保存为可评审、授权、撤销的团队插件。后端 FastAPI+PostgreSQL，前端 Electron 桌面客户端，提供源码启动与 Docker 团队部署两种方式；处于公开 beta，官方建议在生产使用前先行评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个请求附带验收标准，独立 AI 审查+人工签收
- 7 种 harness 经适配器/ACP 接入，会话中途可切换并保留历史
- 插件评审、按人/团队授权、可撤销，含角色/用量/成本/审计日志
- 支持源码启动与 Docker 自托管部署

## 适用场景

- 把需求派给自己或同事的 agent 并按验收标准签收
- 将个人调通的 AI 工作方法沉淀为团队插件复用
- 组织内统一管理多个 agent harness 与模型使用

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: ## The AI-native engine for teams and their agents
> L167: A harness is the agent runtime that does the work. It is not the model. SoduWork connects every harness through on

## 星数曲线

```mermaid
xychart-beta
    title "mdiri-ai/SoduWork 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 8769 --> 10706
    line [8930, 9088, 9418, 9550, 9798, 9954, 10100, 10208, 10278, 10396, 10459, 10490, 10515, 10545, 10440, 10466, 10480, 10499, 10443, 10437, 10433, 10435, 10434, 10360, 10359, 10358, 10358]
```

2026-11-29 8,930 → 2026-12-28 10,358（+1,428）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3f2807d8dbc7` · [字段定义](../../DATASET.md)*
