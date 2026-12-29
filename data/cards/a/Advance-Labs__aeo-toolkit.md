# Advance-Labs/aeo-toolkit

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Advance-Labs/aeo-toolkit) · [官网](https://advancelabs.dev/tools) · 组织维护

**面向站点主与开发者的 AEO 审计工具包：检查 AI 引擎是否引用你的页面**

TypeScript monorepo，提供 44 条技术 SEO 与 AEO 检查（31 技术 + 13 AEO）及 14 信号 E-E-A-T 评分，覆盖抓取、HTML 解析、JSON-LD 校验与评分。六个包发布到 npm，含 Chrome 扩展（本地运行、无遥测）与 24 个 agent 技能。开源核心为 Apache-2.0；托管平台与两个 MCP 服务器（72 个工具）为私有仓库的专有部分，需登录账号使用。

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

- 44 条审计检查与 14 信号 E-E-A-T 评分，输出加权分项报告
- Chrome 扩展在浏览器本地运行，无账号、无服务器、无遥测
- 24 个 agent 技能，58 条评分规则每条对应一个技能并在 CI 强制校验
- 两个托管 MCP 服务器（12+40 工具）接入 Claude Code / Cursor / Windsurf 等客户端

## 适用场景

- 审计我的网站在 AI 助手回答中的可引用性并按优先级修复
- 给 Chrome 装扩展随手查看任意页面的 AI-ready 分数
- 在 Claude Code 中安装插件，让 agent 按技能修复 AEO 问题并复检
- 生成 llms.txt 与结构化数据模板补齐缺失的抓取提示文件

## 场景标签

 · 领域:网络工具/搜索优化

## 证据(README 行号)

> L18: > Open-source TypeScript packages for **Answer Engine Optimization (AEO)**, Generative Engine Optimization (GEO), a
> L60: The hosted technical audit runs **44 checks** (31 technical SEO + 13 AEO) across crawlability,
> L141: One command installs all the skills **and** the two MCP servers into Claude Code:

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `2f1e6ebf94a9` · [字段定义](../../DATASET.md)*
