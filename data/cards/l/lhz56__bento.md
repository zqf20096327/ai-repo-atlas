# lhz56/bento

⭐ 345 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/lhz56/bento) · [官网](https://takeitapart.app) · 个人维护

**用现有 AI 套餐拆解 GitHub 仓库并生成可运行课程的 Mac 应用**

开源 Electron 应用：粘贴 GitHub 仓库链接生成代码蓝图图，提问后由本机已登录的 AI CLI（claude/codex/gemini/copilot）撰写课程并在 WebAssembly 沙箱中运行代码、逐行解释。内置 30 个已拆解的知名项目、32 个工程技巧、34 个可伸缩的面试谜题与 7 条学习路径。无需 API key 与账号，本地模型可选；支持 PR 走读与项目跟随，走读功能不依赖 AI。Mac 提供签名安装包，Windows/Linux 为早期构建。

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

- 提问生成可运行课程：沙箱执行代码并逐行解释
- 粘贴 GitHub 链接生成代码蓝图，支持 PR Before/After 走读
- 驱动本机已登录的 claude/codex/gemini/copilot CLI，无 API key 与账号
- 支持 Ollama、LM Studio 等本地模型（OpenAI chat 协议）

## 适用场景

- 学习真实开源项目（React、SQLite、Redis 等）的内部实现
- 拆解自己的仓库并向他人展示项目如何工作
- 准备技术面试：算法随数据规模伸缩的现场演示
- 离线/本地模型环境下学习编程

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L36:  A question typed into Bento becomes a lesson that writes itself, runs its code, and explains every line in plain E
> L48:  How it works: you ask, the AI already signed in on your Mac writes a lesson, Bento runs it in a sandbox. All on yo
> L86: Any one is enough. Bento drives the official tool already signed in on your computer, with its tools switched off, 

## 星数曲线

```mermaid
xychart-beta
    title "lhz56/bento 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 0 --> 378
    line [7, 11, 15, 17, 19, 23, 26, 28, 206, 328, 340, 345]
```

2026-11-29 7 → 2026-12-13 345（+338）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `9ead1191631e` · [字段定义](../../DATASET.md)*
