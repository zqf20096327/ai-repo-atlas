# Advance-Labs/aeo-toolkit

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Advance-Labs/aeo-toolkit) · [官网](https://advancelabs.dev/tools) · 组织维护

**面向站长的 AI 搜索可见度审计工具集（44 项 AEO/SEO 检查）**

TypeScript monorepo 形式的 Answer Engine Optimization 工具集：爬取网站后按 44 条规则（31 条技术 SEO + 13 条 AEO）评分并给出修复清单，另含 14 信号 E-E-A-T 评分器、Schema.org JSON-LD 校验、llms.txt 生成、Chrome 扩展以及 24 个供编码 agent 使用的修复技能。开放核心模式：审计引擎、爬虫、解析器与扩展以 Apache-2.0 发布到 npm，托管平台与两个 MCP 服务器已转为私有仓库。提供浏览器免安装使用与月度托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 44 项检查（31 技术 SEO + 13 AEO）评分引擎，Apache-2.0 发布到 npm
- Chrome 扩展对任意页面输出 0-100 AI 就绪分与字母等级，可导出 PDF
- 24 个 agent 技能，58 条评分规则各有唯一归属技能并由 CI 强制
- 托管 MCP 服务器暴露 85 个工具（research 12 + toolkit 73）供 MCP 客户端接入

## 适用场景

- 审计网站在 AI 助手回答中的可引用性并获取修复清单
- 在浏览器或工具栏即时检查单页的 AI 就绪度
- 为 Claude Code 等编码 agent 安装 AEO 修复技能与 MCP 工具
- 生成站点缺失的 llms.txt 等爬取提示文件

## 场景标签

 · 领域:SEO/AI 搜索优化工具

## 证据(README 行号)

> L18: > Open-source TypeScript packages for **Answer Engine Optimization (AEO)**, Generative Engine Optimization (GEO), a
> L60: The hosted technical audit runs **44 checks** (31 technical SEO + 13 AEO) across crawlability,
> L134: The MCP servers tell an agent **what is wrong**. The skills tell it **how to fix it** in

## 星数曲线

```mermaid
xychart-beta
    title "Advance-Labs/aeo-toolkit 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-14 11 → 2026-12-29 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `b8b29359fb20` · [字段定义](../../DATASET.md)*
