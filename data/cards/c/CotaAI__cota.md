# CotaAI/cota

⭐ 34 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/CotaAI/cota) · [官网](https://cotaai.github.io/cota/) · 组织维护 · 中文 README

**面向开发者的 Bot 构建与部署平台：用标注对话案例组织可靠智能体**

Cota 是一个 Bot 开发与部署平台，面向懂业务、愿意编辑 YAML/Markdown 并维护运行环境的开发者。核心机制是用 Skill 描述能力、用 Policy（YAML/Markdown 业务案例）指导做法，模型按需检索案例而非每次注入；提供 cota init/run/shell/eval 命令行工作流、Trace 执行记录工作台、基于 LLM 评委的对话评测与版本比较，Bot 可通过聊天入口或 Bot 文件夹交付。限制：单进程执行边界，无托管云平台与可视化搭建，自动优化仍在规划中。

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

- Skill 定义能力、Policy 业务案例指导做法，模型按需检索 policy_guidance
- cota eval 用 LLM 评委按验证集逐项评判，支持 compare 版本比较
- 工作台 Trace 查看工具、子 Bot 与模型请求，可导出 Policy 草稿
- 交付方式：聊天服务入口或含配置/案例的 Bot 文件夹独立部署

## 适用场景

- 给自己搭一个长期使用的个人助手，保留对话与记忆
- 搭客服或业务助手，对接业务接口按会话管理历史
- 给团队或社群做被 @ 回应的群聊助手
- 把自己的网页/小程序通过 HTTP/WebSocket 接入 Bot 能力

## 场景标签

`聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Bot 开发与部署平台
> L4:  面向开发者和 Bot 创作者的开发与部署平台，让不具备深厚 Agent 工程经验的人，也能将模型、Skill 和业务规则组合成可靠、可维护、可持续优化的 Bot，并通过服务入口或机器人包交付给自己或他人使用。
> L12:  Cota 工作方式：用 Skill 和 Policy 定义业务，Bot 在对话中选择能力并调用工具，保留执行记录并评测，最后通过聊天入口或 Bot 文件夹交付。开发者根据记录人工修改业务案例，再验证效果。

## 星数曲线

```mermaid
xychart-beta
    title "CotaAI/cota 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-19", "2027-01-02"]
    y-axis "stars" 31 --> 35
    line [32, 34, 34]
```

2026-12-04 32 → 2027-01-02 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c9a36f12eb32` · [字段定义](../../DATASET.md)*
