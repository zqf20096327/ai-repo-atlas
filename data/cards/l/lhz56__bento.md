# lhz56/bento

⭐ 381 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lhz56/bento) · [官网](https://takeitapart.app) · 个人维护

**粘贴 GitHub 仓库生成可运行代码讲解课的 Mac 免费应用**

桌面/网页应用：输入问题或粘贴 GitHub 仓库链接，AI 生成可运行、逐行配白话解释的编程课程，并在本地沙箱中运行代码；支持拆解 30 个知名开源项目的结构蓝图、PR 走读、本地 Git 变更审查与提示词检查。关键机制是驱动本机已登录的官方 AI CLI 并关闭其工具调用，只让模型输出文本；无 API key、无账号、应用无遥测。要求 macOS 13+，Windows/Linux 为早期未签名构建；桌面应用离线部分可不依赖 AI 运行。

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

- 驱动本机已登录的 Claude/ChatGPT/Gemini/Copilot CLI，无需 API key 与账号
- 生成可运行的课程并在本地 WebAssembly CPython 沙箱执行
- 支持本地模型后端（Ollama、LM Studio、OpenAI chat 协议），数据不出本机
- 内置 30 个已拆解项目、34 个算法谜题与 MCP 客户端接入

## 适用场景

- 粘贴任意 GitHub 仓库学习其内部架构与关键机制
- 让 AI 讲解并演示某个算法或工程问题
- 审查自己 agent 修改的本地 Git 变更
- 准备技术面试：做规模化谜题与实时排序竞赛

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5:  A free, open-source app that teaches how real software is built, using the Claude, ChatGPT, Gemini or Copilot plan 
> L39:  A question typed into Bento becomes a lesson that writes itself, runs its code, and explains every line in plain E
> L51:  How it works: you ask, the AI already signed in on your Mac writes a lesson, Bento runs it in a sandbox. All on yo

## 星数曲线

```mermaid
xychart-beta
    title "lhz56/bento 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 418
    line [7, 11, 15, 17, 19, 23, 26, 28, 206, 328, 340, 345, 347, 359, 371, 373, 379, 381]
```

2026-11-29 7 → 2026-12-19 381（+374）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7638d4d59b49` · [字段定义](../../DATASET.md)*
