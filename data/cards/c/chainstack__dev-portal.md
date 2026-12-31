# chainstack/dev-portal

⭐ 13 · MDX · 推送 2026-12-30 · [GitHub](https://github.com/chainstack/dev-portal) · [官网](https://docs.chainstack.com) · 组织维护

**Chainstack 云与自托管产品的文档站源码，供开发者与 AI agent 读取**

Chainstack Developer Portal 的源码仓库，文档运行在 Mintlify 上，覆盖 Chainstack Cloud（托管区块链基础设施）与 Self-Hosted（自托管部署）两条产品线。除普通文档浏览与可交互 RPC API 调试外，面向 AI agent 提供多种接入方式：Chainstack MCP server（检索文档、部署节点、领取测试网资金、查询价格与平台状态）、llms.txt 索引、skill.md、页面 .md 后缀、页面菜单跳转各聊天工具，以及公开的 MDX 源码。贡献流程围绕 release notes 编写与 mint CLI 本地预览展开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chainstack MCP server 支持检索文档并部署节点、领取测试网资金、查询价格与平台状态
- 提供 llms.txt/llms-full.txt、skill.md 与页面 .md 后缀供 agent 读取
- 交互式 RPC 节点 API 参考，可在浏览器内直接发送调用
- 提供 node-options 与 self-hosted deployments 两份 JSON 主清单用于生成表格

## 适用场景

- 查阅 Chainstack Cloud 与 Self-Hosted 的部署文档与 release notes
- 让 AI agent 通过 MCP 检索 Chainstack 文档并执行节点部署等操作
- 本地预览并贡献文档改动、添加 release notes
- 基于 JSON 主清单生成自定义节点选项表格

## 场景标签

 · 领域:开发者文档/区块链基础设施

## 证据(README 行号)

> L3: This is the source for the Chainstack Developer Portal, the documentation for Chainstack Cloud and Chainstack Self-H
> L11: * Chainstack MCP server — `https://mcp.chainstack.com/mcp`. Searches the docs and also deploys nodes, requests test
> L12: * llms.txt — an index of the docs with a nested index per section. llms-full.txt has the full text of every page.

## 星数曲线

```mermaid
xychart-beta
    title "chainstack/dev-portal 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [14, 13, 13]
```

2026-12-02 14 → 2026-12-31 13（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `00ebba03cd91` · [字段定义](../../DATASET.md)*
