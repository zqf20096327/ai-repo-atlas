# zgsm-ai/everything-ai-coding

⭐ 206 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/zgsm-ai/everything-ai-coding) · [官网](https://zgsm-ai.github.io/everything-ai-coding/) · 组织维护 · 中文 README

**给编程 AI agent 用户聚合精选 MCP/Skills/Rules/Prompts 资源并一键安装**

以知识库形式持续从 9+ 上游来源收集、去重、评分 MCP Server（5254 条）、Skills（31198 条）、Rules（243 条）、Prompts（1035 条）、Plugins（3357 条）五类资源。每条目带 LLM 六维评分与新鲜度、星标等健康信号，复合分 `LLM×0.85 + health×0.15`，周更流水线经同步、合并、评估、下载、打包、发布六步维护。另以 CLI（Coding Hub）形式安装在 Claude Code、Costrict、Opencode、VSCode Costrict 四个平台内，提供 search/browse/install 等斜杠命令，install.sh/install.ps1 一键安装。插件机制主要面向 Claude Code，opencode 部分兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 5 类共 5 万余条编程 AI 资源，9+ 上游来源去重后带质量评分
- 评分公式 final_score = LLM×0.85 + health×0.15，含新鲜度与星标健康信号
- 以 CLI 形式嵌入 Claude Code/Costrict/Opencode/VSCode Costrict 四平台，支持 search/install/uninstall/evo 命令
- install.sh/install.ps1 自动检测宿主平台，支持 agent 自动安装流程

## 适用场景

- 在 AI 编码工具里用一条命令搜索并安装可用的 MCP server 或 skill
- 安装前查看条目的评分、新鲜度与社区热度再决定是否采用
- 搭建自研 agent 时寻找可复用的规则集与提示词模板

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L24: Everything AI Coding is a **curated knowledge base** that continuously collects, deduplicates, enriches, and scores
> L193: Everything AI Coding supports four AI coding platforms. The resource catalog is shared, while command names and in
> L108: |MCP|awesome-mcp-servers · Awesome-MCP-ZH · mcp.so · registry.modelcontextprotocol.io (official registry, `active`

## 星数曲线

```mermaid
xychart-beta
    title "zgsm-ai/everything-ai-coding 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-30", "2026-12-06"]
    y-axis "stars" 205 --> 208
    line [206, 207, 206, 206]
```

2026-11-06 206 → 2026-12-06 206（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0fa1b564996d` · [字段定义](../../DATASET.md)*
