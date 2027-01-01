# jgwy/herald

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/jgwy/herald) · [官网](https://herald.astrollect.com) · 个人维护 · 中文 README

**自托管 AI 智能体平台：接入团队聊天渠道运行容器化任务**

自托管的 agent 平台，由一个内核将聊天渠道（飞书/Lark、QQ、微信）、CLI 客户端与 Web 仪表盘接入统一调度器，每个任务在独立容器中运行，容器无直接外网访问且不持有凭据。支持可插拔执行器（Claude Code、Codex、Antigravity、OpenCode、Pi、ACP），服务端 broker 按身份、空间与授权校验任务的所有外部动作。提供空间隔离、审批流程、知识库、扩展 SDK。需要 Linux 服务器、Docker 与 Node.js 26；当前为早期版本，界面与数据库结构可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每任务独立隔离容器，经只读出口代理访问网络且不持有凭据
- 服务端 broker 按身份/空间/授权校验每个外部动作
- 可插拔执行器与仪表盘中的模型路由配置
- 扩展 SDK 提供工具、HTTP 路由、CLI 命令与后台任务

## 适用场景

- 在飞书/QQ/微信团队聊天中接入自托管 agent
- 为任务执行提供容器隔离与外部动作审批
- 按空间隔离凭据、知识库与会话的多团队部署

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Herald is a self-hosted agent platform. One kernel connects chat channels (Feishu/Lark, QQ, WeChat), a command-line 
> L14: - **Model routing.** Configure the order of harnesses in the dashboard. Use execution profiles to assign providers 

## 星数曲线

```mermaid
xychart-beta
    title "jgwy/herald 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8051c0dfd1c2` · [字段定义](../../DATASET.md)*
