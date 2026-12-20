# microsoft/aspire-skills

⭐ 112 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/microsoft/aspire-skills) · [官网](https://aspire.dev/get-started/aspire-skills/) · 组织维护

**为 AI 编码代理提供 Aspire 分布式应用技能与插件包**

微软官方的 Aspire 技能包与插件市场，供 AI 编码代理识别 Aspire 工作区、正确调用 Aspire CLI、将常见工作路由到专门技能，并提供可视化扩展（环境检查、资源计划确认、AppHost 工作台）。安装路径覆盖 Aspire CLI 内建 agent setup、GitHub Copilot 应用/CLI、Claude Code、Gemini CLI、Cursor CLI、Codex CLI、OpenCode 等多种代理宿主；支持版本固定与自动更新由客户端负责。仓库含 skills、extensions、opencode 目录与评估文件，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 Aspire 技能：初始化、编排、部署、监控、迁移、终端自动化
- 3 个扩展：aspire-doctor 环境检查、aspireify 计划确认、AppHost 工作台
- 支持 8 种以上代理宿主的安装路径（Copilot/Claude/Gemini/Cursor/Codex/OpenCode 等）
- Aspire CLI 注册技能源，客户端负责获取更新，支持版本 pin

## 适用场景

- 让 AI 编码代理在 Aspire 项目中执行初始化与编排任务
- 为已有仓库添加 Aspire 骨架并接入代理指引
- 通过代理完成 Aspire 应用的发布、部署与遥测诊断

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Aspire Skills is a plugin, skill pack, and extension pack for AI coding agents working on Aspire distributed applica
> L5: It helps agents recognize Aspire workspaces, use the Aspire CLI correctly, route common work to focused skills inste
> L37: Choose the path that matches your agent host.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/aspire-skills 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 94 --> 113
    line [95, 96, 97, 98, 101, 102, 103, 104, 105, 106, 107, 109, 110, 111, 112, 112]
```

2026-11-21 95 → 2026-12-20 112（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `49ebaba662ec` · [字段定义](../../DATASET.md)*
