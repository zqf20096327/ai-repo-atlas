# octree-labs/octree

⭐ 309 · TypeScript · LGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/octree-labs/octree) · [官网](https://useoctree.com) · 组织维护

**面向学术/技术写作者的 AI 辅助 LaTeX 编辑器**

Octree 是一个 Web 端 AI 驱动 LaTeX 编辑器：基于 Monaco 编辑器书写 LaTeX，通过 Claude 对话生成文档与编辑建议，并调用 Go + TeX Live 编译服务输出 PDF。架构由 Next.js 应用、独立 agent 服务器（端口 8787）与编译服务（端口 3001）组成，数据库与认证用 Supabase，计费用 Stripe。支持自托管：agent 服务器提供 Docker 生产部署，编译服务含部署脚本与 JWT 鉴权选项。运行需 Node.js 18+、Go 1.21+、TeX 发行版及 Anthropic API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Monaco 编辑器内写作，与 Claude 对话生成文档与编辑建议
- 独立编译服务（Go + TeX Live）提供 /compile 与 /synctex API
- agent 服务器与编译服务均可独立自托管，agent 提供 Docker 部署
- 编译 API 支持 JWT 鉴权（SUPABASE_JWT_SECRET 可选）

## 适用场景

- 学术与技术文档的 LaTeX 写作与 AI 辅助编辑
- 自托管一套带 PDF 编译的 LaTeX 编辑环境
- 将编译服务或 AI agent 作为独立服务部署复用

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Write, edit, and compile LaTeX with AI assistance. Chat with Claude to generate documents,
> L22: Octree is an AI-powered LaTeX editor that brings intelligent writing assistance to academic and technical document 
> L88: |AI|Vercel AI SDK, @ai-sdk/anthropic|

## 星数曲线

```mermaid
xychart-beta
    title "octree-labs/octree 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 303 --> 310
    line [304, 305, 306, 307, 308, 306, 307, 308, 309, 309]
```

2026-11-20 304 → 2026-12-19 309（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `dd8d975fc483` · [字段定义](../../DATASET.md)*
