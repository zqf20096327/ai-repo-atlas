# langchain-ai/docs

⭐ 471 · MDX · MIT · 推送 2026-12-16 · [GitHub](https://github.com/langchain-ai/docs) · [官网](https://docs.langchain.com) · 组织维护

**LangChain 项目的统一文档构建流水线仓库**

该仓库包含 LangChain 系列项目（LangChain、LangGraph、LangSmith、LangChain Labs）文档站点的构建流水线，托管于 Mintlify。贡献者通过 git clone 获取源码后，使用 Make 命令进行本地预览、构建、死链检查、孤儿文件清理、lint 与格式化；另提供 docs CLI 工具，支持 MkDocs/Docusaurus 格式迁移、文件移动并更新交叉引用。注意 API 参考站点不在本仓库构建，离线导出功能需 Mintlify Enterprise 计划与 Node.js LTS 20/22。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mintlify 流水线：.mdx 源文件在 /src，构建产物在 /build
- docs CLI 支持 MkDocs/Docusaurus 格式迁移与文件移动
- make 命令覆盖死链检查、孤儿文件清理、Vale 文风 lint
- make skills 将 .agents/skills 链接为 Claude Code 技能目录

## 适用场景

- 为 LangChain 系列文档提交修改并本地预览
- 将旧 MkDocs/Docusaurus 文档迁移到 Mintlify 格式
- 检查文档站点的死链与未被引用的页面

## 场景标签

 · 领域:开发者工具/文档

## 证据(README 行号)

> L3: 🦜 **Welcome!** This repository contains the documentation build pipeline for LangChain projects.
> L5: * 🏠 `docs.langchain.com` is our docs home, centralizing documentation for LangChain, LangGraph, LangSmith, and LangC

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/docs 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 451 --> 472
    line [452, 455, 456, 457, 459, 458, 460, 461, 462, 465, 467, 468, 469, 471, 471]
```

2026-11-17 452 → 2026-12-16 471（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `5f3df19be443` · [字段定义](../../DATASET.md)*
