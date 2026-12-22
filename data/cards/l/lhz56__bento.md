# lhz56/bento

⭐ 385 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lhz56/bento) · [官网](https://takeitapart.app) · 个人维护

**给想读懂真实代码的人：粘贴 GitHub 仓库生成可运行课程**

一款开源 Electron 桌面应用（Mac/Windows/Linux，另提供网页版），把 GitHub 仓库解析为可视化蓝图，并将用户提问转化为可在沙箱中运行的课程，逐行解释代码。支持课程生成、拆解 30 个知名项目、PR 走读、本地 Git 变更审查与 prompt 检查等功能，其中变更审查可离线使用。AI 部分调用本机已登录的官方 CLI（Claude/ChatGPT/Gemini/Copilot），无需 API key 与账号，也可指向 Ollama 等本地模型；课程代码以 WebAssembly 版 CPython 在沙箱运行，无遥测。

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

- 提问生成可运行课程：代码可执行、图示动态、逐行通俗解释
- 30 个知名项目已拆解为蓝图，文件路径对照真实仓库校验
- 复用本机已登录的 Claude/ChatGPT/Gemini/Copilot CLI，无需 API key
- Explain my changes 支持 Git 变更审查，部分功能可完全离线使用

## 适用场景

- 学习 React、Redis 等知名开源项目的内部工作原理
- 审查 AI 编程助手提交的本地代码改动
- 准备技术面试的算法与工程谜题练习
- 在无法安装应用的设备上通过网页版拆解仓库

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  Ask anything, get a lesson you can run. Paste any GitHub repo, get its blueprint.
> L5:  A free, open-source app that teaches how real software is built, using the Claude, ChatGPT, Gemini or Copilot plan 
> L51:  How it works: you ask, the AI already signed in on your Mac writes a lesson, Bento runs it in a sandbox. All on yo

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `180dceb61345` · [字段定义](../../DATASET.md)*
