# ProfessionalWiki/MediaWiki-MCP-Server

⭐ 156 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ProfessionalWiki/MediaWiki-MCP-Server) · [官网](https://professional.wiki/en/mediawiki-mcp-server) · 组织维护

**让 LLM 客户端通过 MCP 读写任意 MediaWiki 的服务器**

实现 Model Context Protocol 的服务器，向 LLM 客户端暴露 MediaWiki 操作工具：读取类包括页面/修订/文件/最近更改/搜索/分类等十余种，写入类覆盖页面增删改、移动、保护与文件上传（需 OAuth 授权）。支持多 wiki 配置与运行时增删，扩展包按 wiki 安装的扩展（NeoWiki、Semantic MediaWiki、Cargo、Wikibase 等）动态注册工具，支持 stdio 与 http 传输、托管 OAuth 代理、环境变量控制内容字节上限与日志级别。以 npm 包分发，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 页面读取工具 14 种、写入工具 10 种，含 diff、历史、反链与文件元数据
- 按 wiki 已装扩展动态注册扩展包工具（NeoWiki/Semantic MediaWiki/Bucket/Cargo/Wikibase）
- 支持 stdio 与 http 两种传输、OAuth 认证与多 wiki 运行时管理
- MCP 资源按 wiki 暴露站点信息，且不泄露配置凭据

## 适用场景

- 让 AI 客户端检索、总结本地或远程 wiki 页面
- 通过对话完成页面创建、编辑、移动与文件上传等 wiki 维护操作
- 在知识图谱类 wiki（NeoWiki/Wikibase）上查询与编辑结构化数据

## 场景标签

 · 领域:LLM 基础设施/MCP 工具

## 证据(README 行号)

> L4: An MCP (Model Context Protocol) server that enables Large Language Model (LLM) clients to interact with any MediaWik
> L149: |`MCP_TRANSPORT`|Type of MCP server transport (`stdio` or `http`)|`stdio`|

## 星数曲线

```mermaid
xychart-beta
    title "ProfessionalWiki/MediaWiki-MCP-Server 星数(近 13 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 152 --> 158
    line [153, 154, 155, 156, 157, 156, 157, 156, 157, 156, 157, 156, 156]
```

2026-12-01 153 → 2026-12-30 156（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `fc56b36cfafe` · [字段定义](../../DATASET.md)*
