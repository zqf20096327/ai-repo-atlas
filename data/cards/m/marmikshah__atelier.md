# marmikshah/atelier

⭐ 110 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/marmikshah/atelier) · [官网](https://marmikshah.github.io/atelier/) · 个人维护

**为 AI Agent 提供的无界面像素画编辑与动画工作室**

Atelier 是一个离线、无图形界面的像素画编辑器，支持分层 sprite 与动画制作、像素检查，并导出 PNG、spritesheet、GIF、APNG 与 TrueType 像素字体。可通过 shell 直接使用，或经 MCP 连接 Claude Code、Codex 等 agent，两种接口暴露相同工具集；也支持 Cursor 等 MCP 客户端、Docker 与 HTTP 服务方式运行。文档格式带版本号，编辑以 journal 记录并原子提交；recipe 以 JSON 行记录构建调用，在 CI 中按字节复现示例动画。声明代码 100% 由 AI 编写且未经逐行人工审查。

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

- 导出 PNG、spritesheet、GIF、APNG 与 TrueType 像素字体
- 通过 MCP 连接 Claude Code、Codex 等 agent，CLI 与 agent 接口共享同一工具集
- recipe 为 JSON 行调用日志，CI 逐字节复现示例动画
- 安装脚本可自动向已装 agent 注册绘图工具与技能指南

## 适用场景

- 让 Claude Code 或 Codex 等 agent 直接绘制游戏 sprite 与动画
- 在终端用命令行创建像素画项目
- 游戏开发中生成 spritesheet 与像素字体

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Atelier is an offline, headless pixel-art editor for command-line tools and AI agents. Create layered sprites and an
> L5: Use it directly from a shell, or connect an agent such as Claude Code or Codex through MCP (Model Context Protocol).
> L115: **100% of this code was written by AI.** Atelier began as an experiment in whether agents, using only tool calls, 

## 星数曲线

```mermaid
xychart-beta
    title "marmikshah/atelier 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 44 --> 116
    line [50, 51, 52, 53, 88, 106, 107, 109, 110, 110]
```

2026-12-04 50 → 2026-12-17 110（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `46abfdff5805` · [字段定义](../../DATASET.md)*
