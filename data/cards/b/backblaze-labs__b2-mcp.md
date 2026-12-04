# backblaze-labs/b2-mcp

⭐ 50 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/backblaze-labs/b2-mcp) · [官网](https://backblaze-labs.github.io/b2-mcp/) · 组织维护

**让 MCP 兼容 AI 客户端安全操作 Backblaze B2 存储的服务器**

Backblaze 官方（Backblaze-Labs 孵化）发布的 Model Context Protocol 服务器，向 MCP 兼容客户端暴露 40 个工具：17 个 B2 原生 SDK 控制面操作（桶、应用密钥、Object Lock、Partner/Groups）、19 个 S3 兼容数据面操作（上传/下载/复制/分片/预签名 URL）、4 个存储分析。安全机制包括破坏性操作门控、持久密钥不进入模型上下文、按密钥能力注册工具，并暴露只读 MCP 资源。经 npx、Claude Desktop 扩展或 Docker 运行，需 Node.js 与 B2 应用密钥。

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

- 40 个工具按三类划分：B2 原生 SDK 17 个、S3 数据面 19 个、自定义分析 4 个
- 破坏性操作门控与密钥脱敏机制（file/inline/off 三种密钥输出模式）
- 按密钥能力注册工具，非 master 密钥只见到可用的工具子集
- 附带 skills/ 技能包：备份恢复、最小权限、生命周期等 Markdown 工作流手册

## 适用场景

- 通过 Claude Desktop 等客户端用自然语言管理 B2 桶与文件
- 为 AI 客户端生成受限权限的下载链接或执行上传
- 用分析工具查看存储增长、流出大户与废弃上传

## 场景标签

 · 领域:云存储/AI 工具接入

## 证据(README 行号)

> L22: A Model Context Protocol server for Backblaze B2 Cloud Storage. It lets any MCP-compatible AI client (Claude, and o
> L24: > **This is the official Backblaze B2 MCP server** — `backblaze-labs/b2-mcp`, published as `@backblaze-labs/b2-mcp`

## 星数曲线

```mermaid
xychart-beta
    title "backblaze-labs/b2-mcp 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 44 --> 51
    line [46, 45, 47, 48, 49, 50, 50]
```

2026-11-01 46 → 2026-12-04 50（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `f85866107844` · [字段定义](../../DATASET.md)*
