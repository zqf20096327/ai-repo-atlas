# CodebuffAI/freebuff

⭐ 15,293 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/CodebuffAI/freebuff) · [官网](https://freebuff.com) · 组织维护

**面向开发者的免费广告资助 AI 编码代理，多端可用**

Freebuff 是一个 AI 编码代理产品，提供桌面端（macOS/Windows/Linux）、终端 CLI、浏览器工作区、网站与应用构建器、聊天等多个入口，并附带个人 AI 助手 Buffy。采用 9 个专职 subagent 的编排机制：文件定位、规划、编辑、自审 diff、浏览器测试；桌面端用 git worktree 隔离并行代理。模型目录含 DeepSeek V4.1 Flash 等免费模型，由应用内广告资助，无需 API key；也可接入本地 Claude Code/Codex 或自有 API key。提供开源多代理框架与 @codebuff/sdk 用于构建自定义代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npm install -g freebuff 后在任意项目中运行编码代理
- 9 个专职 subagent 编排：上下文收集、规划、编辑、工具运行、审查
- 桌面端以 git worktree 隔离并行代理，支持本地 Claude Code/Codex 标签页
- 内置托管部署：预览、生产发布、域名、auth 与数据库

## 适用场景

- 在终端或桌面中对现有项目发起代码修改并自动运行检查
- 零安装地在浏览器中构建并部署全栈应用
- 在手机上继续电脑上正在运行的编码会话

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: **The best free AI coding tool and only true ad-funded unlimited coding agent at scale — used by over 1.3 million de
> L63: Freebuff uses 9 specialized subagents instead of sending every task through one model and one prompt. Depending on 
> L89: Freebuff runs on the open multi-agent framework in this repository. The framework handles orchestration, tools, and

## 星数曲线

```mermaid
xychart-beta
    title "CodebuffAI/freebuff 星数(近 16 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14661 --> 15350
    line [14718, 14743, 14809, 14858, 14911, 14955, 15016, 15055, 15088, 15108, 15140, 15156, 15184, 15268, 15293, 15293]
```

2026-12-16 14,718 → 2027-01-02 15,293（+575）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7c680ac9e3d3` · [字段定义](../../DATASET.md)*
