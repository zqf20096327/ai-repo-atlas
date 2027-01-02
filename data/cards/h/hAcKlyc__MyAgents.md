# hAcKlyc/MyAgents

⭐ 618 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/hAcKlyc/MyAgents) · [官网](https://myagents.io) · 个人维护 · 中文 README

**本地优先的个人 AI 助理工作台与自主任务系统**

基于 Tauri 2 + Rust 的桌面应用，面向日常事务的 AI 助理工作台：Task 定时任务配合本地命令检测，仅命中变化时唤醒 AI，平时不消耗模型额度；支持多 Harness 切换（Claude Agent SDK、DeepSeek Harness、托管 Codex 及本机 Claude Code/Codex/Antigravity CLI）并一键接续会话上下文；通过 Channel 接入 Telegram、钉钉、飞书、企业微信等 IM 共用主对话；AgentNet 支持同账号多设备端到端加密组网。数据与记忆以本地文件保存，客户端 Apache-2.0 开源，模型订阅与 AgentNet/Space 服务按对应规则计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Task + 本地命令检测：命中变化才唤醒 AI，平时零 Token 消耗
- 多 Harness 工作台：Claude/Codex/Antigravity/DeepSeek 间切换并接续上下文
- Channel 接入 Telegram、钉钉、飞书、企业微信等，手机与桌面共用主对话
- AgentNet 同账号多设备端到端加密组网，纯文本本地长期记忆

## 适用场景

- 持续盯网页、目录或服务，只在有变化时让 AI 分析
- 桌面做研究写作，出门用手机 IM 继续推进同一条对话
- 多引擎写代码，避免被单一订阅锁死
- 把家里和公司的多台电脑串成个人执行集群

## 场景标签

`AI 助手` `Agent 框架` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11:  免费开源、本地优先的个人 AI 助理工作台与自主任务系统
> L57: 内置 **Claude Agent SDK**、**DeepSeek Harness** 与**托管 Codex**，同时直连本机已安装的 **Claude Code CLI**、**Codex CLI** 与 **Antigra

## 星数曲线

```mermaid
xychart-beta
    title "hAcKlyc/MyAgents 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 599 --> 618
    line [611, 612, 615, 616, 617, 616, 600, 601, 600, 601, 607, 606, 608, 610, 611, 613, 615, 615]
```

2026-12-04 611 → 2027-01-02 615（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7b2f22ad4ad8` · [字段定义](../../DATASET.md)*
