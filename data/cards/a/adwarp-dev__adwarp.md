# adwarp-dev/adwarp

⭐ 26 · TypeScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/adwarp-dev/adwarp) · [官网](https://adwarp.dev) · 组织维护

**给 GTM 团队的开源广告 Agent：对话式创建 LinkedIn/Google 广告**

面向 go-to-market 团队的开源广告 Agent（前身 Liam），通过 MCP 客户端（Claude 等）或终端 CLI 操作 LinkedIn Ads 与 Google Ads：从联系人列表与 brief 批量创建 campaign、构建 matched audiences（可直接读 Salesforce/HubSpot）、转换跟踪选择、绩效报告、竞品广告情报，以及记录 before/after lift 的变更日志。安全机制默认关闭发布：LinkedIn 实体以草稿创建，Google 实体以 paused 创建，上线需显式操作。所有能力同时暴露为 adwarp CLI 命令，凭据使用用户自己的开发者应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server 与 CLI 共享同一引擎，zod schema 保证两接口不漂移
- Google Ads 启动在 1 次 atomic mutate 中完成，服务端先验证
- drafts-first 安全规则：创建默认不可直接上线
- 本地变更日志（changelog.jsonl）支持 before/after lift 分析

## 适用场景

- 从 Salesforce/HubSpot 联系人列表批量生成 LinkedIn 受众与草稿 campaign
- 用自然语言让助手拉取周报并标记波动超过 20% 的指标
- 通过 Ad Library API 查看竞品在投广告与 offer
- 把 CLI 挂到 cron 定时跑绩效汇总

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: **Adwarp** (formerly Liam) is the open-source ad agent for LinkedIn Ads and Google Ads.
> L166: - `@adwarp/mcp`: MCP server (stdio for local; reused by the hosted app). **Primary interface.**
> L210: 2. **As a terminal CLI**, a global `adwarp` command

## 星数曲线

```mermaid
xychart-beta
    title "adwarp-dev/adwarp 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-19", "2026-12-20"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-21 25 → 2026-12-20 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `b32b5ad2c8f5` · [字段定义](../../DATASET.md)*
