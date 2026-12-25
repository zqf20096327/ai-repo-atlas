# OndagoAI/agent-session-interchange-format

⭐ 35 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/OndagoAI/agent-session-interchange-format) · [官网](https://ondagoai.github.io/agent-session-interchange-format/) · 组织维护

**开放、厂商中立的 AI agent 会话交换格式规范**

ASIF 定义用于跨工具/云/机器迁移 agent 会话的数据模型，覆盖对话历史、选定模型输入、附件、工具结果与续作状态，附带 JSON Schema 与校验示例。仓库提供 Python 与 TypeScript 两个 CLI，支持会话验证、上下文投影、文件树恢复、打包/签名与脱敏审计。当前为 0.4 评审草案，真实源/目标适配器与在线多 agent 协调仍属待完成项。目标用户是构建 agent、编码工具、云运行时与编排系统的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记录对话、选定输入、附件、工具交互与未完成工作的会话数据模型
- Python 与 TypeScript 两套 CLI：验证、投影、恢复、打包/签名、脱敏审计
- 结构化 JSON Schema 与带校验的合成示例
- 跨机器场景含工作区路径映射与目标前置条件评估

## 适用场景

- 在笔记本启动任务后把会话迁移到云端继续执行
- 让不同提供商的多个 agent 协作同一会话并保留各自署名
- 任务中途换用另一个 agent 或模型继续工作
- 把项目会话完整移交给团队成员或归档检查

## 场景标签

 · 领域:AI agent 基础设施/数据格式规范

## 证据(README 行号)

> L7: ASIF is a proposed open format for agent sessions. It records the conversation together with selected model inputs, 
> L47: ASIF **0.4** is a review draft of the session data model. Changes and migration from 0.3 explain the compatibility 
> L53: If you build agents, coding tools, cloud runtimes or orchestration systems, bring a session that exposes a missing 

## 星数曲线

```mermaid
xychart-beta
    title "OndagoAI/agent-session-interchange-format 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-12-18 33 → 2026-12-25 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `1eef0faa1c12` · [字段定义](../../DATASET.md)*
