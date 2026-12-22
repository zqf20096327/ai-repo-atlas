# lhz56/bento

⭐ 385 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lhz56/bento) · [官网](https://takeitapart.app) · 个人维护

**把任意 GitHub 仓库拆解成可运行课程的 Mac 学习应用**

一款开源桌面应用（Electron 构建）：粘贴 GitHub 仓库链接可生成该项目的结构蓝图与逐行讲解；提问会生成可在沙箱中运行的课程代码并配可视化动画。支持对本地 Git 项目做改动讲解、提交回顾、prompt 核对与修复草稿生成；内置 30 个已拆解的知名项目和 34 个算法谜题。AI 部分驱动本机已登录的官方 CLI（claude/codex 等），也可指向本地模型，无 API key、无账号、桌面端无遥测。提供 Mac/Windows/Linux 安装包与浏览器版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 粘贴 GitHub 链接生成项目蓝图，点击任意部分查看真实文件
- 课程代码在本地沙箱运行（CPython in WebAssembly），每行配通俗解释
- 复用已订阅的 Claude/ChatGPT/Gemini/Copilot 或本地模型（Ollama、LM Studio、OpenAI 协议）
- 提供 MCP 地址，可接入 ChatGPT/Claude/Codex/Cursor 并提供 Explain my changes 等本地 Git 审阅功能

## 适用场景

- 学习真实开源项目（React、SQLite、Redis 等）的内部工作方式
- 用可运行的课程理解算法与工程技巧
- 让 AI 讲解自己项目的改动或上一个 commit
- 准备技术面试（34 个规模化谜题与排序竞速）

## 场景标签

`教程课程` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L39:  A question typed into Bento becomes a lesson that writes itself, runs its code, and explains every line in plain E
> L51:  How it works: you ask, the AI already signed in on your Mac writes a lesson, Bento runs it in a sandbox. All on yo
> L123: Any one is enough. Bento drives the official tool already signed in on your computer, with its tools switched off,

## 星数曲线

```mermaid
xychart-beta
    title "lhz56/bento 星数(近 21 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 422
    line [7, 11, 15, 17, 19, 23, 26, 28, 206, 328, 340, 345, 347, 359, 371, 373, 379, 381, 384, 385, 385]
```

2026-11-29 7 → 2026-12-22 385（+378）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2b2be72c6e6a` · [字段定义](../../DATASET.md)*
