# squirrelscan/squirrelscan

⭐ 356 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/squirrelscan/squirrelscan) · [官网](https://squirrelscan.com) · 组织维护

**给编程 agent 用的网站 QA 审计 CLI：380+ 规则给出可执行修复**

开源 CLI 网站质量审计工具，覆盖 SEO、性能、安全、无障碍、agent 体验等 15 类共 380+ 条规则，输出带具体修复指令的报告，并提供 LLM 优化输出格式。可从终端直接运行，也可作为托管/本地 MCP 服务器接入 Claude Code、Cursor、Codex 等编程 agent，附带 audit-website 技能驱动审计—修复—复审循环。核心 CLI 开源（MIT），托管 API、云审计与 Pro/Team 功能（定时审计、邮件监控等）为独立私有服务。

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

- 380+ 条规则、15 个类别的确定性网站审计
- MCP 服务器 + Agent Skills + Claude Code 插件三种 agent 接入方式
- 7 种输出格式，含面向 LLM 的优化输出
- 增量爬取：ETag/Last-Modified/内容哈希、断点续爬与爬取历史对比

## 适用场景

- 让编程 agent 自动审计网站并按报告修复问题
- CI 中对站点做 SEO/安全/无障碍回归检查
- 评估站点对 AI 爬虫和 agent 的可读性（llms.txt、AGENTS.md 等）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: squirrelscan is an Open Source cli tool for website QA: 380+ checks across performance, security, accessibility, SEO
> L9: Combine your coding agent with a deterministic and extensible audit tool.
> L222: The complete local CLI, crawler, audit engine, rules, report generators, CLI-facing cloud clients, and documentati

## 星数曲线

```mermaid
xychart-beta
    title "squirrelscan/squirrelscan 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 332 --> 358
    line [334, 336, 337, 339, 340, 341, 342, 343, 344, 345, 346, 349, 350, 351, 352, 354, 355, 356, 356]
```

2026-11-25 334 → 2026-12-24 356（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c92f86cc3c88` · [字段定义](../../DATASET.md)*
