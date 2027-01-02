# vinpatel/aeorank

⭐ 24 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/vinpatel/aeorank) · [官网](https://aeorank.dev) · 个人维护

**给开发者做的网站 AI 可见性扫描工具，评分并生成 AI 可读文件**

AEOrank 是一个 CLI/CI 工具，扫描任意网站 URL，按 5 大支柱共 36 个确定性维度输出 0–100 分与等级，并生成 llms.txt、CLAUDE.md、JSON-LD 结构化数据等 8 个供 AI 爬虫读取的文件。提供 CLI、GitHub Action、GitHub App 三种使用方式，可在 robots.txt 屏蔽 GPTBot/ClaudeBot 等爬虫时使 PR 检查失败；另有 11 个框架插件与实验性托管面板。以 npm 包分发，MIT 许可，作者 Vin Patel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 维度（权重合计 100）的 0–100 评分与 A+–F 等级
- 生成 llms.txt、llms-full.txt、CLAUDE.md、schema.json 等 8 个文件
- GitHub App 零配置 PR 检查，AI 爬虫被屏蔽时判定失败
- 11 个框架插件（Next.js/Astro/Nuxt 等）生成同类文件

## 适用场景

- 上线前检查网站内容能否被 AI 搜索引擎抓取和解析
- 在 CI 流水线中把关 AI 爬虫访问配置
- 为站点批量生成 llms.txt 等面向 LLM 的说明文件

## 场景标签

 · 领域:开发者工具/网站优化

## 证据(README 行号)

> L20: npx aeorank-cli scan https://your-site.com
> L66: Install the AEOrank GitHub App on your repo. Every PR automatically gets an AEO score as a Check Run — no YAML, no 
> L77: ## 36 dimensions in 5 pillars

## 星数曲线

```mermaid
xychart-beta
    title "vinpatel/aeorank 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-18", "2026-12-24", "2027-01-02"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 24, 24]
```

2026-12-04 20 → 2027-01-02 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0e1a8dc5abe5` · [字段定义](../../DATASET.md)*
