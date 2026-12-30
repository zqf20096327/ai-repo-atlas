# zernio-dev/madison

⭐ 220 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/zernio-dev/madison) · [官网](https://www.madison.sh) · 组织维护

**自托管 AI agent，监控并管理 Google 与 Meta 广告账户**

面向付费媒体的开源 AI agent，通过 Zernio Ads API 读取 Google Ads 与 Meta Ads 账户：按小时/天/周定时巡检并按严重度报告问题，聊天问答展示数据依据，从公司文件夹知识生成广告文案，请求可固化为定时例程。所有广告修改仅暂存，需用户在 Web 应用中批准，可托管云端或一条命令自托管于 Docker。需要 Zernio 账户与模型密钥（Claude/OpenAI/Gemini）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定时巡检 Google Ads 与 Meta Ads 账户并按严重度列出问题与建议操作
- 广告修改暂存制：用户在 Web 应用批准或拒绝，一键暂停自动规则
- 从公司文件夹生成广告文案，可通过聊天引导生成公司知识文件
- 支持 Claude Code/Codex/Gemini CLI 代理式安装，npx 一条命令自托管

## 适用场景

- 让 AI 每小时巡检我的 Google/Meta 广告账户并报告异常
- 让 AI 起草广告文案后再人工批准上线
- 把重复的广告检查固化为定时例程自动运行

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Madison is an open source AI agent for your Google and Meta ads
> L44: - **It watches.** Sweeps read your Google Ads and Meta Ads accounts every hour, day and week, and report what needs
> L48: - **It does not change ads by itself.** It stages each ad change, and you approve or reject it in the web app. The 

## 星数曲线

```mermaid
xychart-beta
    title "zernio-dev/madison 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 57 --> 234
    line [71, 168, 183, 189, 203, 220]
```

2026-12-24 71 → 2026-12-30 220（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fab8cc417072` · [字段定义](../../DATASET.md)*
