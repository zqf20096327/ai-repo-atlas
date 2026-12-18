# lhz56/bento

⭐ 381 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lhz56/bento) · [官网](https://takeitapart.app) · 个人维护

**面向学习者的代码解析教学应用：粘贴 GitHub 仓库生成可运行课程**

一个开源桌面/网页应用，用户粘贴任意 GitHub 仓库链接后获得该项目的结构图（blueprint）、工具链说明、热点分析、文件分类与搜索，并可通过提问让 AI 生成可运行、逐行带解释的课程代码，在本地 WebAssembly 沙箱中执行。它驱动用户本机已登录的 AI CLI（claude/codex/gemini/copilot），也支持连接本地模型；无需 API key 与账号。限制：Windows/Linux 为未签名的早期构建，跟随项目数上限为 6 个，PR 检查范围为最近 30 个已关闭 PR。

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

- 提问生成可运行课程，代码在本地沙箱执行
- 驱动本机已登录的 Claude/ChatGPT/Gemini/Copilot CLI，无需 API key
- 30 个预解析项目（React、SQLite、Redis、Ollama 等），文件路径经真实仓库校验
- PR 走查与挑战题目可在无 AI 模式下使用

## 适用场景

- 粘贴仓库链接，学习真实开源项目的内部结构
- 让 AI 把算法问题写成可运行、带讲解的课程
- 走查开源项目的 pull request，查看前后代码差异

## 场景标签

`教程课程` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3:  Ask anything, get a lesson you can run. Paste any GitHub repo, get its blueprint.
> L51:  How it works: you ask, the AI already signed in on your Mac writes a lesson, Bento runs it in a sandbox. All on yo
> L95: Any one is enough. Bento drives the official tool already signed in on your computer, with its tools switched off, 

## 星数曲线

```mermaid
xychart-beta
    title "lhz56/bento 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 416
    line [7, 11, 15, 17, 19, 23, 26, 28, 206, 328, 340, 345, 347, 359, 371, 373, 379]
```

2026-11-29 7 → 2026-12-18 379（+372）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `2771feb8b02b` · [字段定义](../../DATASET.md)*
