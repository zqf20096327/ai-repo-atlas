# Hilbert-beinghappy/seektty

⭐ 182 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Hilbert-beinghappy/seektty) · 个人维护 · 中文 README

**DeepSeek Harness 的 Claude Code 风格终端工作区界面**

SeekTTY 是一个面向 DeepSeek Harness（dsh）的终端工作区插件/启动器，用户在项目目录运行 deepseek 命令即可使用 Harness 的 Agent、Session、模型、权限、插件与持久化服务。模型、Provider、MCP 服务器等目录从运行中的 Harness 动态发现，SeekTTY 本身不持有运行时状态。支持全屏与终端原生双模式、流式 Markdown、语法高亮、图片附件、子代理树浏览、主题与中英文切换；需 Node.js 与 pnpm 构建，通过 dsh plugin 机制安装，依赖特定版本的官方 dsh（版本不匹配会拒绝安装）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从运行中的 Harness 动态发现模型、Provider、Skill 与 MCP 服务器
- 可选 Clarify 插件提供引导式 /clarify 需求澄清工作流，配合原生 /plan
- 全屏/终端原生双模式，支持 tmux 滚动回写与 transcript replay
- VS Code 主题导入、调色板生成与中英文实时切换

## 适用场景

- 在终端里以 Claude Code 风格操作 DeepSeek Harness 的编码代理会话
- 通过 /clarify 逐问澄清需求后再生成实现计划
- 在多工作区、多 Profile 之间创建、恢复和切换代理会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A terminal workspace for DeepSeek Harness.
> L29: Run `deepseek` from a project directory to use the native Agent, Session, model, permission, Settings, Profile, plu
> L150: |Agents, models, and permissions|Dynamic Agent Presets, Providers, models, reasoning efforts, and permission prese

## 星数曲线

```mermaid
xychart-beta
    title "Hilbert-beinghappy/seektty 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-25", "2026-12-28", "2027-01-01"]
    y-axis "stars" 180 --> 193
    line [192, 182, 181, 182, 182]
```

2026-12-02 192 → 2027-01-01 182（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3846785f64c0` · [字段定义](../../DATASET.md)*
