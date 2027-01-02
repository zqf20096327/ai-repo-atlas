# Wolfe-Jam/faf-cli

⭐ 48 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Wolfe-Jam/faf-cli) · [官网](https://faf.one) · 个人维护

**为 AI 编码 agent 生成统一上下文文件的 CLI 工具**

faf-cli 从仓库实际技术栈中检测事实，写入 IANA 注册的 .faf 格式文件（application/vnd.faf+yaml），再由 export/sync 命令生成 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 及 Copilot instructions。提供栈检测打分（0-100%，33 槽位）、交互式确认（faf go）、事实核对（faf check --facts）、语义 diff、pre-commit 钩子与 CI Test Receipt。需 Bun 或 Node 22+ 运行，可编译为单文件二进制。文档站点为 docs.faf.one。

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

- 一个 .faf 文件导出为 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 等多种 agent 上下文文件
- 从仓库检测技术栈并打分（Always-33 槽位模型，0-100%）
- faf check --facts 将 .faf 事实与仓库比对，支持 CI 中 --fail-on-mismatch
- Git-native：上下文随代码版本化，提供 hooks、diff、语义 log

## 适用场景

- 给项目生成一份可被多种 AI agent 读取的统一上下文文件
- 在 CI 中校验 agent 上下文与仓库实际状态是否一致
- 避免每次向 AI 重复解释项目背景

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L12: One IANA-registered `.faf` file (`application/vnd.faf+yaml`) becomes `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` and `.cu
> L29: - **One file, every agent:** `bunx faf-cli export` and `bunx faf-cli sync` write `AGENTS.md`, `CLAUDE.md`, `GEMINI.

## 星数曲线

```mermaid
xychart-beta
    title "Wolfe-Jam/faf-cli 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-16", "2027-01-02"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-12-04 46 → 2027-01-02 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `9995b9e477f9` · [字段定义](../../DATASET.md)*
