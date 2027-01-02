# acryldev/acryl

⭐ 865 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/acryldev/acryl) · [官网](https://acryl.dev) · 组织维护

**插件化构建 agentic 应用的开源平台与框架**

ACRYL 提供一个构建 agentic 应用（Blend）的平台与框架：应用由可热替换的 Cordis 插件（UI、数据、服务）组装，内置聊天 agent 及 Claude Code、Codex、Pi 等驱动在应用文件夹内构建应用；用户修改以版本化 Blend 层保存、回滚并分享到 GitHub 与商店。以 acryl CLI 提供，Control Center 可运行于终端、桌面、Web 或 TUI，应用可部署到自有 WebBoxes。开发需 Node.js 22.19+、npm 与 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 应用由可热替换插件组成，每个应用内含可对话操作的 agent
- 支持 Claude Code、Codex、Pi、ACP 协议 agent 及内置 PTY 终端作为驱动
- 修改以版本化 Blend 层保存，可回滚、分享至 GitHub 并列入商店
- 同一应用可作为桌面（Electron）、Web、TUI 运行或部署到 WebBoxes

## 适用场景

- 用插件拼装一个可由用户通过对话持续改造的应用
- 将应用发布为 Blend 供他人复制并保留其自有修改层
- 在同一框架下以桌面、Web 或终端形式交付应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L47: Build agentic apps from plugins. Start blank, grow with an agent, share what you make. ACRYL is the open platform a
> L71: 1. **Building blocks, not source code.** Every app is assembled from Cordis plugins: UI, data and actions behind st
> L72: 2. **The agent builds with those blocks.** ACRYL's chat, and Claude Code, Codex or Pi, operate the app through its 

## 星数曲线

```mermaid
xychart-beta
    title "acryldev/acryl 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 229 --> 922
    line [286, 287, 286, 289, 290, 294, 295, 296, 299, 303, 305, 557, 658, 714, 712, 864, 862, 863, 862, 865, 864, 863, 863]
```

2026-12-04 286 → 2027-01-02 863（+577）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7ece9a1abcb3` · [字段定义](../../DATASET.md)*
