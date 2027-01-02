# riba2534/happyclaw

⭐ 856 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/riba2534/happyclaw) · [官网](https://happyclaw.cc/) · 个人维护 · 中文 README

**自托管多用户 Claude Code 工作台：8 渠道长期在线运行 Agent**

基于 Claude Agent SDK for TypeScript 的自托管智能体服务，把 Claude Code 运行时封装为多用户 Web 服务，支持从浏览器与飞书、Telegram、QQ、钉钉、微信、企业微信、Discord、WhatsApp 八种消息渠道接入同一套智能体。按「智能体→工作区→会话」层级隔离身份、文件与上下文；普通成员默认在非 root Docker 沙箱执行，管理员可用宿主机模式；提供调度自动化、Workspace Memory、Skills/MCP 治理、用量计费与 RBAC。需 Node.js 22+ 与 GNU Make，多人部署需 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web + 8 种 IM 渠道统一接入，多账号按用户隔离
- 智能体/工作区/会话三层模型，宿主机与 Docker 双执行模式
- Anthropic 官方、ChatGPT 订阅、20 余家厂商预设与自定义兼容端点，支持轮询/加权/故障转移
- Cron 自动化运行真实会话，带停止条件、安静模式与撞额度自动继续

## 适用场景

- 把 Claude Code 智能体挂到飞书/微信群里给团队长期使用
- 自托管多用户 Agent 平台，成员间工作区与凭据隔离
- 定时自动化任务：检查新剧集、跑脚本并回推结果到聊天渠道
- 聚合多家模型厂商凭据并按智能体切换默认模型

## 场景标签

`编码 Agent` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L34: HappyClaw 是一个基于 Claude Agent SDK for TypeScript 的自托管 AI 智能体系统。它把完整的 Claude Code 运行时封装成一个可持续运行的多用户服务，让你可以从浏览器、飞书、Tel
> L44: - **宿主机与容器双模式** — 管理员可以使用授权的本机项目目录，普通成员默认在 Docker 沙箱中运行。
> L261: > Claude Code CLI 不需要单独安装。项目依赖中已经包含与 Claude Agent SDK 配套、版本锁定的 Claude Code 运行时。

## 星数曲线

```mermaid
xychart-beta
    title "riba2534/happyclaw 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 849 --> 857
    line [850, 852, 853, 851, 852, 853, 854, 853, 855, 856, 856]
```

2026-12-04 850 → 2027-01-02 856（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `a09226feea89` · [字段定义](../../DATASET.md)*
