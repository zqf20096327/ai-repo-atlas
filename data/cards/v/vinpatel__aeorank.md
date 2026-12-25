# vinpatel/aeorank

⭐ 24 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/vinpatel/aeorank) · [官网](https://aeorank.dev) · 个人维护

**给开发者的网站 AI 可见度扫描 CLI，评分并生成修复文件**

AEOrank 是一个 AEO（答案引擎优化）工具：通过 CLI 扫描任意 URL，按 12 个维度（llms.txt、schema.org、AI 爬虫访问等）输出 0–100 评分，并生成 8 个面向 AI 的文件（llms.txt、llms-full.txt、CLAUDE.md、schema.json、robots-patch.txt 等）。提供三种使用方式：CLI、GitHub App（PR 自动 Check）、GitHub Action（可配置爬虫被封时使 PR 失败）。另有 11 个框架插件与实验性 SaaS 仪表盘。MIT 许可，npm 发布版本为 0.1.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 维度 0–100 评分，输出 JSON 与 md/html 报告
- 生成 8 个 AI 可读文件（llms.txt、CLAUDE.md、schema.json 等）
- GitHub Action 可在 GPTBot/ClaudeBot 等被封时使 PR 失败
- 提供 11 个框架插件（Next.js/Astro/Nuxt 等）

## 适用场景

- 扫描自己的网站，看 AI 爬虫能否正常抓取内容
- 在 CI 流水线中把 AEO 分数作为门禁检查
- 为站点批量生成 llms.txt 等 AI 可读文件
- 替代付费监控服务做自托管的 AEO 检查

## 场景标签

 · 领域:开发者工具/网站优化

## 证据(README 行号)

> L7:  AEOrank scores crawler access and extractability 0–100 across 12 dimensions (<code>aeorank-cli@0.1.1</code>), then 
> L82: Install the AEOrank GitHub App on your repo. Every PR automatically gets an AEO score as a Check Run — no YAML, no 

## 星数曲线

```mermaid
xychart-beta
    title "vinpatel/aeorank 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 24, 24]
```

2026-11-26 20 → 2026-12-25 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1c42e5d8f4a6` · [字段定义](../../DATASET.md)*
