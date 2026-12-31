# zernio-dev/madison

⭐ 222 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/zernio-dev/madison) · [官网](https://www.madison.sh) · 组织维护

**为广告投放者监控与管理 Google/Meta 广告的开源 AI agent**

面向付费媒体投放者的自托管 AI agent：按小时/天/周扫描 Google Ads 与 Meta Ads 账户，报告需人工处理的问题；提供监控页（按严重度列出问题与建议操作）和聊天问答；从公司文件夹的知识生成广告文案；可把请求固化为定时执行的 routine。所有广告变更需在 Web 应用中人工批准。通过 Zernio Ads API 读取广告账户，支持 Claude/OpenAI/Gemini 模型密钥，Docker 单命令安装。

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

- 定时扫描 Google Ads 与 Meta Ads 账户并报告问题
- 广告变更暂存待人工批准，支持一键暂停自动规则
- 基于公司文件夹知识撰写广告文案
- npx 单命令自托管，全部部件以 Docker 运行

## 适用场景

- 让 AI 每小时巡检我的 Google/Meta 广告账户并提示异常
- 在聊天里向 AI 询问广告系列数据表现
- 用我公司的品牌知识让 AI 起草广告文案

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  Madison is an open source AI agent for your Google and Meta ads
> L44: - **It watches.** Sweeps read your Google Ads and Meta Ads accounts every hour, day and week, and report what needs
> L50: Madison reads the ad accounts through Zernio. You can connect them in Madison. In the cloud you log in with Zernio 

## 星数曲线

```mermaid
xychart-beta
    title "zernio-dev/madison 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 56 --> 237
    line [71, 168, 183, 189, 203, 220, 222]
```

2026-12-24 71 → 2026-12-31 222（+151）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f65ae5fe7b2d` · [字段定义](../../DATASET.md)*
