# zernio-dev/madison

⭐ 222 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/zernio-dev/madison) · [官网](https://www.madison.sh) · 组织维护

**面向广告投放者的 Google/Meta 广告 AI 监控代理**

自托管的开源 AI 代理，连接用户的 Google Ads 与 Meta Ads 账户：按小时/天/周扫描账户并报告问题，通过聊天回答广告活动相关提问，基于公司知识文件夹生成广告文案，可把请求编排为定时任务。所有广告变更均先暂存，由用户在 Web 应用中批准或拒绝。通过 Zernio Ads API 读取广告账户，需 Zernio 账户与 Claude/OpenAI/Gemini 模型密钥；提供 npx 一键安装、shell 脚本与源码克隆三种方式，基于 Docker 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按小时/天/周定时扫描 Google Ads 与 Meta Ads 账户并按严重度列出问题
- 广告变更暂存制：代理不直接改广告，需用户在 Web 应用批准
- 从公司文件夹构建知识库（company brain）用于生成广告文案
- 支持 Claude Code、Codex、Gemini CLI 代理自动完成安装流程

## 适用场景

- 让 AI 持续监控 Google/Meta 广告账户并汇报需人工处理的问题
- 通过聊天查询广告活动的数据与表现
- 基于公司资料批量生成广告文案
- 定时自动执行重复的广告检查任务

## 场景标签

`AI 写作` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L44: - **It watches.** Sweeps read your Google Ads and Meta Ads accounts every hour, day and week, and report what needs
> L50: Madison reads the ad accounts through Zernio. You can connect them in Madison. In the cloud you log in with Zernio 

## 星数曲线

```mermaid
xychart-beta
    title "zernio-dev/madison 星数(近 8 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 56 --> 237
    line [71, 168, 183, 189, 203, 220, 222, 222]
```

2026-12-24 71 → 2027-01-01 222（+151）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `59382a7aa590` · [字段定义](../../DATASET.md)*
