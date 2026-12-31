# Backblaze/b2-mcp

⭐ 53 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Backblaze/b2-mcp) · [官网](https://backblaze-labs.github.io/b2-mcp/) · 组织维护

**让 MCP 客户端通过 40 个工具安全操作 Backblaze B2 存储**

Model Context Protocol 服务器，将 Backblaze B2 云存储暴露给任意 MCP 兼容 AI 客户端：17 个 B2 原生 SDK 工具（桶、应用密钥、Object Lock、Partner/Groups）、19 个 S3 数据面工具（上传/下载/复制/分块/预签名 URL）与 4 个自定义分析工具（存储增长、流出排名、废弃上传）。提供 stdio 与 HTTP 两种传输；破坏性操作默认需确认或阻断，持久密钥默认不进入模型上下文，工具注册按密钥能力裁剪。经 npm 包与 Docker 镜像分发，现处于 Backblaze-Labs 孵化阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40 个工具分三类：B2 原生 SDK 17 个、S3 数据面 19 个、自定义分析 4 个
- 破坏性操作默认门控（confirm/elicit/block/allow 四种策略）
- 持久密钥可通过 file/off 模式隔离，默认不进入模型上下文
- stdio 与 HTTP 双传输，支持 Docker 与多种托管部署指南

## 适用场景

- 在 Claude Desktop 等客户端里用对话列出/上传/管理 B2 桶与文件
- 用非主密钥以最小权限让 AI 客户端操作存储
- 生成限时预签名下载链接或清点废弃分块上传
- 自托管 HTTP 服务给多个客户端集中提供 B2 工具面

## 场景标签

 · 领域:云存储/MCP 基础设施

## 证据(README 行号)

> L22: A Model Context Protocol server for Backblaze B2 Cloud Storage. It lets any MCP-compatible AI client (Claude, and o
> L26: **40 tools, assigned by backing category:**
> L63: The canonical package name is `@backblaze-labs/b2-mcp` and the canonical binary is `b2-mcp` (`b2-mcp-server` is a t

## 星数曲线

```mermaid
xychart-beta
    title "Backblaze/b2-mcp 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 49 --> 54
    line [50, 52, 53, 53]
```

2026-12-19 50 → 2026-12-31 53（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d4a386f13c26` · [字段定义](../../DATASET.md)*
