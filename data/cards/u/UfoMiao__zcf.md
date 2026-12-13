# UfoMiao/zcf

⭐ 6,060 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/UfoMiao/zcf) · [官网](http://zcf.ufomiao.com/) · 个人维护 · 中文 README

**为 AI 编码工具统一安装与写入各自配置的 CLI**

ZCF 是一个 CLI 工具，维护单一配置文件（provider、MCP 服务器、skills），按用户选择的工具安装并调用各工具自身命令写入其配置，支持 Claude Code、Codex、OpenCode、Cursor CLI 等 7 种工具。提供 plan 预览变更 diff、apply 安装写入、update 借助工具自带更新器更新等命令；写入前备份文件、只修改其管理的键、保留注释与格式。README 声明 v5 为重写版尚未发布，npm 上的 npx zcf 仍是 v3，v5 需从源码运行。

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

- 单一配置管理 provider、MCP 服务器与 skills
- 调用各工具自身命令写入配置（如 claude mcp add-json）
- plan 命令预览每条命令与文件变更 diff
- 写入前备份、只改托管键、不打印密钥

## 适用场景

- 同时使用多个 AI 编码工具时统一管理配置
- 迁移或初始化 Claude Code/Codex 等 CLI 的 MCP 与 skills 设置
- 预览配置变更后再应用以避免误改

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L17: > One config for all your AI coding tools. ZCF installs the tools you pick and writes each one's own settings.
> L26: Supported tools: Claude Code, Codex, Antigravity CLI, OpenCode, Cursor CLI, Pi and DeepSeek Harness.
> L33: npx zcf plan       # see every command and a diff of each file ZCF would edit

## 星数曲线

```mermaid
xychart-beta
    title "UfoMiao/zcf 星数(近 17 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 6058 --> 6073
    line [6070, 6069, 6070, 6072, 6068, 6066, 6065, 6066, 6067, 6066, 6062, 6060, 6059, 6060, 6062, 6061, 6060]
```

2026-11-14 6,070 → 2026-12-13 6,060（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `bc1afd19a087` · [字段定义](../../DATASET.md)*
