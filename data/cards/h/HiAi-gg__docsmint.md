# HiAi-gg/docsmint

⭐ 72 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/HiAi-gg/docsmint) · [官网](https://docsmint.com) · 组织维护

**自托管知识库：人写文档，AI agent 经 MCP 读取检索**

DocsMint 是一个可自托管的文档知识库工作区：用富文本/Markdown 编写并按文件夹、分类、标签组织文档，检索结合关键词、语义、容错与图关系，文档编辑后后台自动刷新索引。对外通过 MCP（stdio 桥与 Streamable HTTP，24 个工具）、REST、TypeScript SDK 与 CLI 让 agent 搜索、读取和更新同一份知识；凭据支持全局与按类别 scope 的 key。部署方式为 Docker Compose（含 PostgreSQL、Redis、SeaweedFS、Caddy），或使用托管的 DocsMint Cloud（Free 档含每月 200 次 MCP 调用限制）。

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

- MCP 服务器提供 24 工具/2 提示/3 资源，另有 REST、SDK 与 CLI 四种接入方式
- 混合检索：关键词+语义+拼写容错+图关系，支持跨语言
- 文档编辑与元数据变更后台自动刷新检索索引
- 类别级 read/edit/write 权限控制 agent 可访问范围

## 适用场景

- 搭建个人或团队的文档/笔记知识库
- 让自己的 AI agent 通过 MCP 搜索和更新文档
- 内网环境用 Docker 自托管整套检索服务

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: Write and organize notes, guides, and project documentation in one workspace.
> L7: agents access to the same documents through MCP, REST, the SDK, or CLI.
> L64: **Self-hosted alternative:** run DocsMint with Docker, create an API

## 星数曲线

```mermaid
xychart-beta
    title "HiAi-gg/docsmint 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-20", "2026-12-07"]
    y-axis "stars" 69 --> 112
    line [109, 74, 75, 72, 72]
```

2026-11-07 109 → 2026-12-07 72（-37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `4bed14aeaaf1` · [字段定义](../../DATASET.md)*
