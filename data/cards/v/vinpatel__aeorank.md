# vinpatel/aeorank

⭐ 22 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/vinpatel/aeorank) · [官网](https://aeorank.dev) · 个人维护

**为开发者扫描网站的 AI 可见性评分与修复文件生成 CLI**

以 CLI/GitHub Action/GitHub App 三种形式运行：扫描指定 URL，按 12 个维度（llms.txt、schema.org、AI 爬虫可访问性等，权重分高/中/低）输出 0–100 分报告，并生成 8 个面向 AI 爬虫的文件（llms.txt、llms-full.txt、CLAUDE.md、JSON-LD、robots-patch.txt 等）。支持 11 个框架插件（Next.js/Astro/Nuxt 等），提供实验性托管仪表盘（免费档 1 站点 3 次/月，Pro $29）。CLI 无限次使用，MIT 许可，可自托管；不承诺引用保证。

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

- 12 维度 0–100 评分，JSON 输出便于脚本处理
- 生成 8 个 AI 可读文件（llms.txt/CLAUDE.md/JSON-LD 等）
- GitHub Action 可在 robots.txt 屏蔽 GPTBot/ClaudeBot 等爬虫时使 PR 检查失败
- 11 个框架插件一键生成 AEO 文件，支持自托管

## 适用场景

- 在 CI 中设置 AEO 分数门槛，拦截屏蔽 AI 爬虫的 PR
- 为网站批量生成 llms.txt 等面向 LLM 爬虫的文件
- 给 Next.js/Astro 等框架项目添加 AEO 文件生成配置

## 场景标签

 · 领域:开发者工具/网站优化

## 证据(README 行号)

> L7:  AEOrank scores crawler access and extractability 0–100 across 12 dimensions (<code>aeorank-cli@0.1.1</code>), then 
> L66: ### 1. CLI — scan any URL
> L153: ## SaaS Dashboard (experimental)

## 星数曲线

```mermaid
xychart-beta
    title "vinpatel/aeorank 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-10", "2026-12-18", "2026-12-20"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-21 20 → 2026-12-20 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `ea97eccb9625` · [字段定义](../../DATASET.md)*
