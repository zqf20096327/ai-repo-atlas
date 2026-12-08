# DC-ET/mao

⭐ 31 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/DC-ET/mao) · [官网](https://mao.etarch.cn/welcome) · 组织维护 · 中文 README

**团队级 AI Agent 自托管平台：一次部署全员共用岗位智能体**

将 Agent 作为团队基础设施：服务端集中配置模型 API Key、工具与按岗位定义的智能体（RBAC 权限），成员经浏览器、CLI、飞书/钉钉/微信、Android、Electron 桌面端或 Embed SDK 直接调用，无需本地安装运行环境。内核为自研 Think-Act-Observe Agent Harness，支持上下文压缩与后台子代理并发；内置经验库、会话与成本全量留痕、月度预算拦截、容器级运行隔离。需 Node.js 22+ 与 MySQL 8 自行部署，不提供官方 SaaS 托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次部署全员共用，集中管理模型 Key、账号与 RBAC 权限
- 按岗位定义智能体，绑定系统提示词（版本回滚）、Skill、MCP 与 HTTP 工具
- 多端接入：Web/CLI/飞书/钉钉/微信/Android/Electron/Embed SDK
- CLOUD/LOCAL 双执行边界、Docker 容器隔离与高危操作审批

## 适用场景

- 团队自托管统一的 Agent 平台，成员免配置直接使用
- 为研发、运维、客服、数据分析分别构建岗位智能体
- 在飞书/钉钉/微信群里 @ 智能体交办任务
- 需要会话留痕、成本核算与预算拦截的企业部署

## 场景标签

`Agent 框架` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5:  团队级 AI Agent 自托管平台
> L24: **Mao 将 Agent 作为团队基础设施来构建。** 在服务端集中配置模型、工具与岗位智能体，团队成员无需安装运行环境，打开浏览器、手机、终端、飞书、钉钉、微信或内部业务系统即可直接调用。所有会话、操作与成本全量落库，经验随岗
> L30: - **全终端与 IM 原生触达** — 同一批智能体同时接入 Web、桌面端、移动端、CLI、飞书、钉钉、微信及内部网页浮窗。

## 星数曲线

```mermaid
xychart-beta
    title "DC-ET/mao 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-07 31 → 2026-12-08 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `747c52a72e75` · [字段定义](../../DATASET.md)*
