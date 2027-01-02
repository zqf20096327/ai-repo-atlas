# krewbot-organization/LocalMuse

⭐ 38 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/krewbot-organization/LocalMuse) · [官网](https://krewbot.com) · 组织维护

**Mac/iPhone 本地个人 AI 助理，Meta Muse 的开源替代**

面向个人用户的本地优先助理应用：将收件箱、日历与浏览器接入同一 agent，支持在 Apple silicon 上本地推理、Claude/ChatGPT 订阅登录、API key 或 OpenAI 兼容模型服务器四种模型接入方式。记忆以可编辑的 Markdown wiki 存储，动作执行前需在 Mac 或 iPhone 上审批。Mac 应用签名分发，也可 Docker 自托管于 Linux 或从源码构建；本地推理要求 Apple silicon，8 GB 配置不支持 shell 访问与后台 worker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持本地推理（llama.cpp/DwarfStar/lamq MLX）与 Claude/ChatGPT 订阅、API key、OpenAI 兼容端点多种模型接入
- 按内存分档（8–96 GB）推荐 Hugging Face 模型与引擎
- Markdown wiki 记忆、背景检查的 Feed/To-do、浏览器 computer use
- Docker 自托管与源码构建路径，MIT 许可

## 适用场景

- 让 agent 跨邮件和日历查找航班确认并起草回复
- 在 Mac 上本地运行模型处理私密邮件而不上云
- 通过 iPhone 远程审批助理的后台操作
- 在 Linux 服务器上 Docker 自托管个人助理

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  KrewBot connects your inbox, calendar and browser in one personal agent. It remembers your preferences,
> L102: |An Apple silicon Mac|Run on this Mac for local inference without an AI account|

## 星数曲线

```mermaid
xychart-beta
    title "krewbot-organization/LocalMuse 星数(近 17 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 41
    line [5, 7, 5, 7, 8, 13, 20, 22, 30, 31, 30, 32, 33, 36, 37, 38, 38]
```

2026-12-05 5 → 2027-01-02 38（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8945e35e6581` · [字段定义](../../DATASET.md)*
