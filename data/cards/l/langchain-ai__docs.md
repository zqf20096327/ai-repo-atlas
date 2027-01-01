# langchain-ai/docs

⭐ 480 · MDX · MIT · 推送 2026-12-31 · [GitHub](https://github.com/langchain-ai/docs) · [官网](https://docs.langchain.com) · 组织维护

**为 LangChain 系列项目贡献与构建统一文档的仓库**

该仓库包含 LangChain、LangGraph、LangSmith 等项目文档（docs.langchain.com）的构建流水线，基于 Mintlify，源文件为 /src 下的 .mdx，构建产物在 /build。提供 git clone 后经 make install / make dev 进行本地预览的工作流，配套 make build、断链检查、孤儿文件清理、markdown 与英文文案 lint（Vale、Codespell）等 Make 命令，以及 docs CLI（uv run docs）用于 MkDocs/Docusaurus 格式迁移、文件移动更新交叉引用与热重载开发服务器。API 参考站点不由此仓库构建，离线导出需 Mintlify Enterprise 计划。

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

- Mintlify 文档流水线：.mdx 源文件构建至 /build 目录
- make dev / docs dev 支持文件监听、热重载与浏览器自动刷新
- docs CLI 支持 MkDocs 与 Docusaurus 内容迁移及交叉引用更新
- Vale 文案 lint、Codespell 拼写检查与断链/孤儿文件检查

## 适用场景

- 为 LangChain/LangGraph/LangSmith 文档提交修改前本地预览
- 将 MkDocs 或 Docusaurus 格式文档迁移到 Mintlify 格式
- 检查文档断链、拼写与写作风格是否符合规范

## 场景标签

 · 领域:开发者文档/文档构建

## 证据(README 行号)

> L3: 🦜 **Welcome!** This repository contains the documentation build pipeline for LangChain projects.
> L54: The Mintlify docs pipeline is structured with `.mdx` source files in `/src` and build artifacts in `/build`. Mintli
> L91: * `make skills` - Link `.agents/skills` into `.claude/skills` for Claude Code. Runs as part of `make install`; re-r

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/docs 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 456 --> 482
    line [458, 460, 461, 462, 465, 467, 468, 469, 471, 472, 473, 475, 476, 477, 479, 480, 480]
```

2026-12-02 458 → 2027-01-01 480（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a78cc5d90407` · [字段定义](../../DATASET.md)*
