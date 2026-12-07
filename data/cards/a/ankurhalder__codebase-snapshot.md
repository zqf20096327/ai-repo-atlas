# ankurhalder/codebase-snapshot

⭐ 8 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ankurhalder/codebase-snapshot) · [官网](https://ankurhalder.github.io/codebase-snapshot/) · 个人维护

**把代码仓库转为可验证的 LLM 上下文快照的 CLI**

面向开发者的 Node.js CLI/MCP 工具：将仓库生成为有字节预算上限的 Markdown 快照，附带 manifest（记录每个包含/排除文件及原因）、密钥脱敏与漂移校验（validate 对比哈希，不一致即非零退出）。支持 impact/guard/brief 等命令，在全新克隆下免配置运行；提供 MCP 服务器（7 个工具）、Claude Code/Codex 等插件安装方式与 JS 编程接口。要求 Node 18+，0.x 版本 CLI 表面可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 快照带 manifest 与 validate 漂移校验，可证明上下文仍与仓库一致
- 默认排除凭据文件并对密钥形状字符串做局部脱敏
- MCP 服务器暴露 7 个工具及 snapshot:// 资源，已列入官方 MCP Registry
- 25 个项目预设自动识别（Next.js/Django/FastAPI 等），多语言结构摘要

## 适用场景

- 为 LLM/agent 提供预算受限、可核验的代码库上下文
- CI 中用 validate 门控上下文新鲜度
- 生成评审简报用于仓库代码审查
- 让 agent 通过 MCP 实时读取脱敏后的仓库内容

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  Turn a codebase into LLM-ready context you can verify.
> L234: The MCP server exposes 7 tools — impact, context, locate, read, validate, explain and generate — plus
> L211: |`mcp`|Serve the repository to an MCP client over stdio.|

## 星数曲线

```mermaid
xychart-beta
    title "ankurhalder/codebase-snapshot 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-07"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-04 8 → 2026-12-07 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d35aec3dec29` · [字段定义](../../DATASET.md)*
