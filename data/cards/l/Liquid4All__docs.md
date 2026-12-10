# Liquid4All/docs

⭐ 34 · MDX · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/Liquid4All/docs) · [官网](https://docs.liquid.ai) · 组织维护

**Liquid AI LFM 开放权重模型的官方文档库**

Liquid AI 的官方文档仓库，托管于 docs.liquid.ai，内容覆盖在笔记本、移动与边缘设备上使用其开放权重 LFM 模型的指南、API 参考与教程。仓库提供 MCP 服务器（https://docs.liquid.ai/mcp），使 Claude Code、Cursor 等 AI 编码工具可实时查询文档；贡献者可用 Mintlify CLI 本地运行文档站点，仓库还内置链接检查与链接快照 CI 工作流防止失效 URL。文档采用 CC BY-SA 4.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管 MCP 服务器，供 AI 编码工具实时查询文档
- Mintlify 驱动的本地开发服务器（mintlify dev）
- 链接快照 CI：URL 移除须显式从 active 移到 deleted
- API 参考页面由 openapi.json 自动生成

## 适用场景

- 在笔记本、手机或边缘设备上部署 LFM 模型时查阅指南
- 让 Claude Code/Cursor 直接检索 Liquid 官方文档作上下文
- 为文档贡献内容并本地预览

## 场景标签

 · 领域:LLM 文档/开发者资源

## 证据(README 行号)

> L12: This is the **official documentation repository** for Liquid AI. It contains comprehensive guides, API references, 
> L20: The Model Context Protocol (MCP) is an open standard that gives AI applications a standardized way to connect to ex

## 星数曲线

```mermaid
xychart-beta
    title "Liquid4All/docs 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-14", "2026-11-27", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 33 --> 36
    line [34, 35, 34, 35, 34, 34]
```

2026-11-11 34 → 2026-12-10 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `322b2a7b0946` · [字段定义](../../DATASET.md)*
