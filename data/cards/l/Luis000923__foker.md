# Luis000923/foker

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Luis000923/foker) · [官网](https://foker.pdsx.org/) · 个人维护

**为 AI 编码代理提供项目地图、最小上下文与校验门的 MCP 基础设施**

Foker 是装在仓库里的 CLI 与 MCP 服务器，面向在 TypeScript monorepo 中使用编码代理的开发者与小团队。它为代理（Claude Code、Codex、OpenCode、Google Antigravity）提供 tree-sitter/PageRank 构建的项目地图、按任务可复现选取的最小上下文包，以及决定任务完成的确定性检查；状态存于 .foker/ 目录，Foker 本身不调用任何 LLM，由代理使用自身会话。需 Node.js 22.14+ 与 Git，通过 npm 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Project Map：tree-sitter + PageRank 构建符号/依赖地图，不消耗 token
- Context Engine：按任务可复现地选择代理可见内容
- MCP 服务器与 foker sync 在四类代理宿主间同步配置、skills 与角色
- 默认安全机制：命令授权、密钥扫描、check-security/check-deps、SSHSIG 签名

## 适用场景

- 在 TypeScript monorepo 中用编码代理时减少 token 消耗与重复读取
- 为代理任务建立显式范围与确定性完成校验
- 多个代理工具间保持同一套配置与工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: > **EN:** Foker is deterministic infrastructure for AI coding agents: project maps, minimal context packs,
> L22: Foker es una CLI y un servidor MCP que se instalan en tu repositorio. Da a tu agente de IA (Claude Code,
> L27: Para desarrolladores y equipos pequeños que usan agentes en monorepos TypeScript.

## 星数曲线

```mermaid
xychart-beta
    title "Luis000923/foker 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-21"]
    y-axis "stars" 13 --> 18
    line [14, 16, 17, 17]
```

2026-12-14 14 → 2026-12-21 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e985fa79c388` · [字段定义](../../DATASET.md)*
