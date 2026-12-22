# yoqu/gonggong-space

⭐ 31 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/yoqu/gonggong-space) · [官网](https://yoqu.github.io/gonggong-space/) · 个人维护 · 中文 README

**小团队自托管群聊，@ 一下让队友机器上的编码 Agent 开工**

自托管的多人 AI 协作平台：每个成员用一句话把本机的 Claude Code、Codex 等 Agent 绑定成群里的 Bot，@ 即派活，Agent 在主人机器上执行，模型调用不经服务器。服务器只做账号、消息路由、预览中继与审计；Agent 经 ACP 协议接入，daemon 主动出站连接。提供审批规则（每次问我/帮我审批/完全允许）、隔离工作区、Git 操作网页化、预览隧道、Skill 市场与四层密钥管理。服务器用 Docker 或 Node.js+pnpm 部署，daemon 支持 macOS/Linux/Windows，也可在 Docker 中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话接入：Agent 自动安装 gg、绑定机器并注册为后台服务
- Agent 经 ACP 协议接入，模型调用从成员本机直发，服务器不调用模型
- 群内实时回传思考/工具调用/命令输出，diff、提交、冲突处理在网页完成
- 内置 gonggong MCP：Bot 可检索群聊记录、互相派任务、维护知识库与定时任务

## 适用场景

- 小团队在同一个群里给彼此机器上的编码 Agent 派活与接力
- Agent 起的网页/接口服务经隧道在群里直接预览
- 通过审批规则与审计记录约束 Bot 在成员机器上的操作范围
- 绑定飞书后在飞书群里 @ Bot 并接收运行卡片

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L25: 共工空间是面向小团队的自托管 AI 协作平台。每个成员把自己的机器接进来——只需把一句话发给本机的 Claude Code 或 Codex——机器上的 Agent 就成了群里可以 @ 的 **Bot**。人和 Bot 在同一个群里
> L65: - 服务器只负责账号、群、消息路由、预览中继和审计，**不保管仓库凭据，也不调用模型**。
> L67: - Agent 经 ACP（Agent Client Protocol） 接入：Claude Code、Codex 走固定版本的适配器，其他 Agent 以插件声明安装与启动方式。

## 星数曲线

```mermaid
xychart-beta
    title "yoqu/gonggong-space 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-09", "2026-12-17", "2026-12-22"]
    y-axis "stars" 22 --> 32
    line [23, 24, 26, 27, 29, 30, 31, 31]
```

2026-11-23 23 → 2026-12-22 31（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `717f3e915065` · [字段定义](../../DATASET.md)*
