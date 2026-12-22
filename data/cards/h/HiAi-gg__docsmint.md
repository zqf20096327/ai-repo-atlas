# HiAi-gg/docsmint

⭐ 72 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/HiAi-gg/docsmint) · [官网](https://docsmint.com) · 组织维护

**给个人与 AI agent 用的自托管知识库：编辑、检索、MCP 接入**

DocsMint 是一个文档知识库工作区：用富文本编辑器或 Markdown 组织笔记与项目文档，支持文件夹/分类/标签管理；检索层结合关键词、语义、容错与图关系做混合搜索，文档修改后后台自动刷新索引。通过 MCP（24 工具、HTTP 与 stdio 桥）、REST、TypeScript SDK 与 CLI 让 agent 读写同一知识库，类别级 key 控制 read/edit/write 权限。提供 DocsMint Cloud 托管或 Docker 自托管两种运行方式，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：关键词、语义、拼写容错与跨语言图关系
- MCP 接入：自托管桥暴露 24 工具、2 prompts、3 resources，另有托管 HTTP 端点
- 类别级凭证授予明确的 read/edit/write 权限
- Docker Compose 一键部署，可搭配 OpenRouter 或本地 Ollama

## 适用场景

- 自托管个人/团队知识库并用 Markdown 管理项目文档
- 让编码 agent 通过 MCP 检索和更新项目知识
- 本地部署并配合 Ollama 做不依赖云 API 的文档检索
- 给外部 CLI/应用开放受限范围的知识库 API

## 场景标签

`知识库管理` `语义搜索` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: **Turn your documents into knowledge you and your AI agents can use.**
> L64: **Self-hosted alternative:** run DocsMint with Docker, create an API
> L80: - **Keep agents close to the source.** Let your tools search, read, and update

## 星数曲线

```mermaid
xychart-beta
    title "HiAi-gg/docsmint 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-12", "2026-12-20", "2026-12-22"]
    y-axis "stars" 71 --> 74
    line [72, 73, 72, 72]
```

2026-11-23 72 → 2026-12-22 72（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ae3bac638a40` · [字段定义](../../DATASET.md)*
