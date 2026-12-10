# pivoshenko/kasetto

⭐ 223 · Rust · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/pivoshenko/kasetto) · [官网](https://kasetto.dev) · 个人维护

**为多 AI Agent 环境提供声明式、可复现的统一管理工具**

Rust 编写的声明式 AI agent 环境管理器：将 skills、commands、subagents、MCP、instructions、plugins 收敛到单个 YAML 配置，支持 extends 继承组合，可全局或按项目作用域应用。同步时读取锁文件、只更新变更内容，并把资产转换为各 agent 的原生格式。支持从 GitHub/GitLab/Bitbucket 等 6 类托管平台拉取公开或私有仓库，提供占位符密钥注入（对接 1Password、Vault 等）。单二进制分发，CI 场景提供 --json 输出与退出码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- skills/commands/subagents/MCP/instructions 五类资产一处声明，自动转换各 agent 原生格式
- 锁文件机制：kasetto.yaml 与 kasetto.lock 共同提交实现团队环境一致
- 密钥以 ${kst_...} 占位符声明，同步时从环境变量或外部密钥管理器解析注入
- 支持 23 个 agent 目标，kst audit 对 skills 与 MCP 提供安全检测

## 适用场景

- 让团队所有成员通过一份共享配置获得一致的 AI agent 环境
- 在多个 agent（Claude Code/Cursor/Codex 等）之间切换而不重建配置
- CI 中用 --locked 校验环境未被漂移
- 为 MCP 配置注入 token 而不把密钥提交进仓库

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L25: Kasetto is a **community-first** project for a different problem: **declarative, reproducible AI environment manage
> L29: - **Agent-agnostic**: use Claude Code, Cursor, Codex, Windsurf, Copilot, Gemini CLI, or any supported agent, and sw

## 星数曲线

```mermaid
xychart-beta
    title "pivoshenko/kasetto 星数(近 8 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-26", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 215 --> 224
    line [216, 217, 218, 219, 220, 221, 223, 223]
```

2026-11-11 216 → 2026-12-10 223（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `572e97ff4cdd` · [字段定义](../../DATASET.md)*
