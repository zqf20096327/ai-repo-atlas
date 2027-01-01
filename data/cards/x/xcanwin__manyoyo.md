# xcanwin/manyoyo

⭐ 14 · JavaScript · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/xcanwin/manyoyo) · [官网](https://xcanwin.github.io/manyoyo/) · 个人维护 · 中文 README

**让 AI 编程智能体在容器沙箱内安全运行的工具**

MANYOYO 将 Claude Code、Codex、Gemini CLI、OpenCode 等 AI 编程智能体放入 Docker/Podman 容器中运行，使其可在 YOLO 模式下执行操作而不直接影响宿主机。提供脚本安装与 npm 两种安装方式，支持网页界面（对话、文件浏览、终端，手机可用）、多 Agent 单入口、集中配置文件管理，并附安全须知说明容器隔离的边界与风险（如 sock 模式暴露 Docker socket、YOLO 模式仍可能执行危险命令）。面向需要在本地安全运行 AI 编程工具的开发者。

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

- 一个入口运行 claude/codex/gemini/opencode 四种 AI 编程智能体
- 基于 Docker/Podman 容器隔离，Agent 仅可见指定工作目录
- 网页界面支持浏览器对话、文件浏览与终端，手机可用
- 一条命令安装/升级/卸载，配置集中于 ~/.manyoyo/manyoyo.json

## 适用场景

- 放心以 YOLO 模式运行 Claude Code 等 AI 编程工具
- 在浏览器或手机上操作沙箱内的编程智能体
- 统一管理多个 AI Agent 的运行配置与挂载参数

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  Open-source sandbox for AI coding agents: run Claude Code, Codex, Gemini CLI and OpenCode in YOLO mode safely insid
> L53: - **容器隔离**：基于 Docker / Podman，Agent 只能看到你给它的工作目录

## 星数曲线

```mermaid
xychart-beta
    title "xcanwin/manyoyo 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-16", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-03 13 → 2027-01-01 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c95dab5eedf0` · [字段定义](../../DATASET.md)*
