# TianyuDu/posterior

⭐ 5 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/TianyuDu/posterior) · [官网](https://tianyudu.github.io/posterior/) · 个人维护

**macOS 应用：向多个 AI agent 提同一问题并生成对比报告**

基于 Electron 的 Mac 应用，把用户问题同时发给面板上的多个命令行 AI agent（Claude Code、Codex、Kimi Code、Gemini），再由一个管理员 agent 在不知答案出处的情况下汇总比较，输出 0-100 共识分数、要点摘要、因子×模型矩阵与数值区间池化估计。agent 为用户本机已登录的官方 CLI，无 API key、无服务器。现状为 alpha，仅提供 Apple Silicon 安装包，Intel Mac 需从源码构建且未经验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同题并发多 agent，管理员匿名汇总生成对比报告
- 共识分数（0-100，五级量表）与因子×模型矩阵
- 数值问题的区间估计与无模型调用的池化统计
- agent 运行于本机已登录的官方 CLI，无需 API key

## 适用场景

- 就创业、学习、技术选型等问题获取多模型第二、第三意见
- 对比多个模型对同一量化问题的估值区间
- 用管理员报告查看各模型的共识与分歧点

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: A Mac app that asks a **panel of AI agents** the same question and has an **administrator** collect their answers.
> L17: A single model gives you one opinion, with its own blind spots and its own sense of what matters most. Posterior as
> L27: The agents are the official command-line tools running on your Mac with your own logins. There are no API keys and 

## 星数曲线

```mermaid
xychart-beta
    title "TianyuDu/posterior 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-12 4 → 2026-12-17 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8ce83fea4961` · [字段定义](../../DATASET.md)*
