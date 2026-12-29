# wang5766171/jishu-hub

⭐ 15 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/wang5766171/jishu-hub) · 个人维护 · 中文 README

**统一管理多个 CLI AI 编码代理的桌面协作平台**

基于 Tauri v2 + Rust 构建的 Windows 桌面应用，把分散的终端、会话日志与手写配置整合到一个界面：支持 Claude Code、OpenAI Codex、Open Code 与内置 Jishu Self 代理并行运行和切换，提供任务指挥中心（一句话目标拆解为步骤、三级审批、卡步监控与重试）、双层 Markdown 记忆与个人指令、三来源插件市场及可视化配置页（模型渠道、权限、主题）。本地优先：会话数据留在各代理本地目录，不上传；首次启动自动检测并引导安装缺失的 Node.js、Git 等运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多代理并行：Claude Code / OpenAI Codex / Open Code / 内置 Jishu Self 在同一界面运行切换
- 任务指挥中心：一句话目标拆解为步骤，三级审批与卡步自动处理
- 全局与项目双层 Markdown 记忆，每轮注入个人指令
- 三来源插件市场（精选 / Pi 扩展生态 / SkillHub），一键场景包与安装引导

## 适用场景

- 在一个桌面界面并行管理多个项目的 CLI 编码代理会话
- 把一个目标交给指挥中心拆解并分派给不同代理执行
- 用可视化表单配置模型渠道，替代手写 JSON 配置

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: AI coding agents are evolving rapidly — Claude Code, OpenAI Codex, Open Code, and more are emerging as powerful CLI
> L18: **Jishu Hub (机枢)** is a multi-agent collaboration platform built on three pillars:
> L21: > - **Local-first** — your data stays yours: session history is kept per project in each agent's own local director

## 星数曲线

```mermaid
xychart-beta
    title "wang5766171/jishu-hub 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `57a17beef759` · [字段定义](../../DATASET.md)*
