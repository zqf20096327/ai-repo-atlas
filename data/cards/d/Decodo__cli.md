# Decodo/cli

⭐ 16 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Decodo/cli) · [官网](https://decodo.com/scraping/web) · 组织维护

**开发者用 CLI：在终端抓取网页与搜索数据供自动化与 AI agent 调用**

Decodo Web Data API 的官方命令行客户端：把 scrape、search、map、crawl、screenshot 等 API 目标封装为子命令，由服务端处理代理轮换、JavaScript 渲染、反爬绕过与 CAPTCHA。输出 JSON/NDJSON/Markdown/PNG，适配 shell 管道、CI/CD 与编码代理子进程调用，提供显式退出码、凭证优先级与异步任务轮询。使用需在 dashboard 注册获取 API key，依赖 Node.js 22+。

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

- 每个 API 目标封装为子命令，可用 decodo targets 枚举
- NDJSON 输出与 TTY/管道自适应，便于脚本与 agent 子进程解析
- 异步 crawl/task 支持 --wait 轮询与超时/退出码约定
- 提供凭证优先级（flag→env→config）与 whoami/reset 管理命令

## 适用场景

- 在 shell 脚本、cron 与 GitHub Actions 中抓取或搜索网页
- 让编码代理以子进程方式调用 decodo search/scrape
- 从终端查询 Amazon/Walmart/Target 等电商目标数据
- 以地理位置参数程序化监测 Google/Bing 搜索结果

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: Scrape websites, search engines, eCommerce platforms, and social media from your terminal without building proxy rot
> L20: It wraps every API target as a subcommand and provides shell-native output modes for structured data extraction, sc
> L30: - **Coding agents**. Invoke scraping as a subprocess from Cursor, Claude Code, Codex, Gemini CLI, or Windsurf.

## 星数曲线

```mermaid
xychart-beta
    title "Decodo/cli 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-10", "2026-12-20", "2026-12-31"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-12-01 13 → 2026-12-31 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c9ac78c76be6` · [字段定义](../../DATASET.md)*
