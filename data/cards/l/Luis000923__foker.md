# Luis000923/foker

⭐ 18 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Luis000923/foker) · [官网](https://foker.pdsx.org/) · 个人维护

**为 AI 编码代理提供项目地图、上下文包与校验门的基础设施**

Foker 是安装到代码仓库中的 CLI 与 MCP 服务器，面向在 TypeScript monorepo 中使用编码代理的开发者与小团队。它不调用任何 LLM、不连接模型 API、不保存密钥，由用户已有的代理（Claude Code、Codex、OpenCode、Antigravity）通过 MCP 或 npx 调用。核心机制：用 tree-sitter 与 PageRank 建立项目地图、按 token 预算生成 Context Pack、以人工授权的确定性 checks 作为任务完成条件；另含 token 预算、安全扫描、SSHSIG 签名审批与 TLA+ 形式化验证模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Project Map：用 tree-sitter 与 PageRank 索引符号、imports 与依赖，不消耗 token
- Context Engine：按 token 预算可复现地选取代理可见的代码
- 任务 gates：显式范围、人工授权 checks 与签名的证据
- 同一套配置、skills 与角色跨四个代理宿主（MCP 与 foker sync）

## 适用场景

- 在 TypeScript monorepo 中让编码代理少读仓库、少花 token
- 要求任务完成后必须通过人工授权的检查才算完成
- 在 Claude Code 与 Codex 之间迁移并续接未完成任务
- 按项目/任务/代理设置 token 与费用上限

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22: Foker es una CLI y un servidor MCP que se instalan en tu repositorio para que tu agente de IA (Claude Code,
> L25: **Foker no llama a ningún LLM.** Foker no se conecta a la API de ningún proveedor de modelos, no guarda claves de A
> L40: Pensado para desarrolladores y equipos pequeños que usan agentes en monorepos TypeScript.

## 星数曲线

```mermaid
xychart-beta
    title "Luis000923/foker 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-27", "2027-01-01"]
    y-axis "stars" 13 --> 19
    line [14, 16, 17, 18, 18]
```

2026-12-14 14 → 2027-01-01 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2015bb62f7d8` · [字段定义](../../DATASET.md)*
