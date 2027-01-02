# wso2/docs-agent-platform

⭐ 13 · MDX · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/wso2/docs-agent-platform) · [官网](https://wso2.com/agent-platform/docs/) · 组织维护

**WSO2 Agent Manager 平台的文档源仓库**

本仓库存放 WSO2 Agent Manager Platform 文档站点的源码，基于 Docusaurus 构建，含 lunr 全文搜索插件。README 内容面向文档贡献者与站点构建者：声明 Node.js 20.19.0 及以上的版本要求（因 ESM-only 包经 require 加载），并说明 package.json 中通过 npm overrides 固定的两个传递依赖（mermaid→katex、docusaurus-lunr-search→parse5）的版本边界原因与升级条件。README 未展开平台自身功能细节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Docusaurus 构建文档站点，含 docusaurus-lunr-search 搜索插件
- 要求 Node.js 20.19.0 或更高版本
- 通过 npm overrides 固定 katex 与 parse5 的传递依赖版本

## 适用场景

- 查阅 WSO2 Agent Manager 平台的官方文档
- 本地构建或参与编写该平台文档站点

## 场景标签

 · 领域:AI Agent 平台/技术文档

## 证据(README 行号)

> L2: Source repository for WSO2 Agent Manager Platform documentation
> L6: - Node.js 20.19.0 or later. The `open` and `flat` overrides resolve to ESM-only packages that Docusaurus and `webpac

## 星数曲线

```mermaid
xychart-beta
    title "wso2/docs-agent-platform 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `ebd160a07551` · [字段定义](../../DATASET.md)*
