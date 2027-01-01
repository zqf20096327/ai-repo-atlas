# zernio-dev/madison

⭐ 222 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/zernio-dev/madison) · [官网](https://www.madison.sh) · 组织维护

**自托管开源 AI 代理：监控并管理 Google/Meta 广告账户**

Madison 通过 Zernio Ads API 连接 Google Ads 与 Meta Ads 账户，按小时/天/周扫描账户并报告问题，支持聊天问答、基于公司资料文件夹生成广告文案，以及按计划运行的例行任务。广告改动一律先暂存、由用户在 Web 应用中批准，另可开启自动改动规则并有总暂停按钮。可云端使用，也可通过 npx、安装脚本或 git clone 自托管运行于 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每小时/天/周扫描 Google Ads 与 Meta Ads 账户并按严重度报告问题
- 广告改动需用户在 Web 应用批准，含一键暂停自动规则
- 从公司文件夹知识生成广告文案（Build my brain 流程）
- 支持 Claude、OpenAI 或 Gemini 模型密钥或登录

## 适用场景

- 让代理持续监控我的广告账户并报告需要人工处理的问题
- 基于公司资料批量起草广告文案并逐条审批
- 把重复的广告检查写成定时例行任务

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  Madison is an open source AI agent for your Google and Meta ads
> L44: - **It watches.** Sweeps read your Google Ads and Meta Ads accounts every hour, day and week, and report what needs
> L46: - **It proposes.** It writes ad copy from the knowledge in your company folder.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0161a3945f2d` · [字段定义](../../DATASET.md)*
