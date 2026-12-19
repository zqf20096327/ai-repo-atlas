# legostin/learn-almost-anything

⭐ 26 · TypeScript · 推送 2026-11-24 · [GitHub](https://github.com/legostin/learn-almost-anything) · [官网](https://github.com/legostin/learn-almost-anything/releases) · 个人维护

**本地桌面 AI 课程生成器：把任意主题变成结构化课程**

Tauri + React 桌面应用，用户输入主题后由本机已登录的 agent CLI（Claude Code、Codex、OpenCode、Command Code）驱动生成完整课程：采访定题、检索资料、编写带图课程、生成测试与作业并批改、抽取闪卡做间隔复习，另支持 TTS 讲座音频、Roadmap 长程规划与基于自有资料的 Space 溯源。课程数据全部存本地，应用本身免费无后端，LLM 调用走用户已有的 Claude Pro/Max 或 ChatGPT 订阅；提供 Docker 私有课程目录服务器与 MCP 课程生成服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整学习闭环：课程、Mermaid 图、理解测试、可运行代码作业批改、间隔复习闪卡
- LLM 调用复用本机已登录的 Claude Code / Codex / OpenCode / Command Code CLI，应用无自有后端
- Space 功能可将课程严格或优先锚定在用户自有文档/仓库，支持自定义 MCP 服务器
- 内置 laa-course MCP server，可从 Claude Code 内直接生成并发布课程

## 适用场景

- 把一个想学的主题系统化成带测试与作业的课程
- 用自研文档/代码库构建内部培训课程并通过私有目录分发给团队
- 为大型学习目标先生成 Roadmap 再逐项展开课程

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: > Type a topic. Get a real course — with lessons, diagrams, tests, homework and spaced review — built by the AI subs
> L86: The app is free and runs no paid backend. Every LLM call goes through an agent CLI **already installed and authenti
> L126: **Stack:** Tauri 2 (desktop shell) · React 19 + TypeScript + Vite · Node sidecar calling `@anthropic-ai/claude-age

## 星数曲线

```mermaid
xychart-beta
    title "legostin/learn-almost-anything 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-19"]
    y-axis "stars" 17 --> 27
    line [18, 19, 22, 24, 25, 24, 26, 26]
```

2026-11-20 18 → 2026-12-19 26（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4a9dd523e81e` · [字段定义](../../DATASET.md)*
