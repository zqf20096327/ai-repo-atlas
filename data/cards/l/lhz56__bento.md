# lhz56/bento

⭐ 388 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/lhz56/bento) · [官网](https://takeitapart.app) · 个人维护

**面向学习者的 Mac 应用：粘贴 GitHub 仓库生成可运行的代码讲解课**

开源 Electron 桌面应用（另有网页版 /try），输入问题或粘贴 GitHub 仓库链接，由已登录的 AI 生成可运行、逐行解释的课程内容，在本地 WebAssembly 沙箱中执行 Python。功能包括拆解 30 个知名开源项目的架构图、pull request 走读、本地 Git 变更审查（Explain my changes / Check my prompt，可离线）、项目 Follow 订阅等。通过驱动本机已登录的官方 AI CLI（claude/codex/gemini/copilot）或本地模型获取输出，无需 API key 与账号。Mac 为签名正式版，Windows/Linux 为未签名的早期构建。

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

- 粘贴 GitHub 链接生成项目蓝图，支持 30 个预拆解知名项目
- 驱动本机已登录的 Claude/ChatGPT/Gemini/Copilot CLI，无需 API key
- 本地 Git 变更审查与 prompt 校验，可完全离线工作
- Python 在 WebAssembly 沙箱运行，桌面版无遥测

## 适用场景

- 学习真实开源项目的内部结构与工程技巧
- 审查 AI agent 对本地项目做出的代码改动
- 为课堂或面试准备可交互运行的算法示例

## 场景标签

`教程课程` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  A free, open-source app that teaches how real software is built, using the Claude, ChatGPT, Gemini or Copilot plan 
> L39:  A question typed into Bento becomes a lesson that writes itself, runs its code, and explains every line in plain E
> L51:  How it works: you ask, the AI already signed in on your Mac writes a lesson, Bento runs it in a sandbox. All on yo

## 星数曲线

```mermaid
xychart-beta
    title "lhz56/bento 星数(近 22 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 426
    line [7, 11, 15, 17, 19, 23, 26, 28, 206, 328, 340, 345, 347, 359, 371, 373, 379, 381, 384, 385, 386, 388]
```

2026-11-29 7 → 2026-12-24 388（+381）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `761af45c3f75` · [字段定义](../../DATASET.md)*
