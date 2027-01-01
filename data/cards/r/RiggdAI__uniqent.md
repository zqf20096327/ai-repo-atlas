# RiggdAI/uniqent

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/RiggdAI/uniqent) · [官网](https://uniqent.ai) · 组织维护

**给 agent 开发者的「大脑」打包器：一处构建，装进任意框架**

Uniqent 将 AI agent 的 persona、MCP 栈、技能、记忆、配置打包为一个签名 .uniqent 文件（Ed25519 签名、打包时秘密扫描保证不带 API key），通过每框架一个的适配器把它翻译为目标框架的原生布局（Claude Code/Hermes/OpenClaw/Codex），安装时本地解析用户自己的凭据并做沙箱干跑。附带 npx 可用的 CLI 与本地优先的可视化构建器 Studio（Tauri 桌面应用，macOS），支持从运行中的 agent 或 Obsidian vault 导入。状态为 pre-1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同一签名 .uniqent 包安装到 Claude Code/Codex/Hermes/OpenClaw 四个框架
- 打包含 fail-closed 秘密扫描与 Ed25519 签名，凭据本地解析
- Obsidian vault 导入与运行中 agent 导出（import-vault/export）
- 本地优先可视化构建器 Studio，带交互式记忆知识图谱

## 适用场景

- 把调好的 agent 大脑一键迁移到另一个框架
- 把 Obsidian 第二大脑 vault 变成可用 agent
- 团队间分享不含密钥的可运行 agent 配置

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: > artifact you can install anywhere. Uniqent is the builder + packager + translator + installer — it
> L63: - 🔁 **Install anywhere** — the same bundle installs into Claude Code, Codex, Hermes, or OpenClaw; the
> L206: - **Install** — four adapters (Claude Code, Codex, Hermes, OpenClaw) + the CLI + Studio's Install button;

## 星数曲线

```mermaid
xychart-beta
    title "RiggdAI/uniqent 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `19d712d81aa4` · [字段定义](../../DATASET.md)*
