# gojodennis/OpenKombai

⭐ 27 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/gojodennis/OpenKombai) · [官网](https://openkombai.vercel.app) · 个人维护

**本地优先的桌面 AI 编码与设计转代码应用**

基于 Electron 的桌面应用：打开项目文件夹即可就代码提问、编辑文件并运行命令，另有 Design 画布可将草图、截图或 Figma 帧生成 HTML 页面并导出。模型来源支持本地 Ollama（可离线无 API key）、Anthropic 等 API key 或 Claude Code/Codex 命令行工具。内置浏览器扩展、定时任务与项目级指令配置；数据保存在本地 ~/.openkombai 目录。安装需 Git 与 Node.js 22.12+，从源码 git clone 后 npm 安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 草图/截图/Figma 帧生成 HTML 并支持审计与导出
- 本地 Ollama 模型可离线聊天，无需 API key
- MCP 相关的浏览器扩展与外部 AI 工具连接
- 内置工具默认可编辑文件与运行命令，可关闭自动批准

## 适用场景

- 在项目文件夹里向 AI 提问并让其修改代码
- 把设计稿或截图快速转成 HTML 页面
- 无 API key 的离线编码助手场景

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: OpenKombai is a free, source-available desktop app that helps you write code and build web pages with AI. Open a pro
> L48: Click **Generate screen** to see the result. Use **Audit** to check for common problems, then **Export HTML** to sa

## 星数曲线

```mermaid
xychart-beta
    title "gojodennis/OpenKombai 星数(近 5 点)"
    x-axis ["2026-11-17", "2026-11-23", "2026-12-04", "2026-12-06", "2026-12-24"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-17 24 → 2026-12-24 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6fe53f3a7753` · [字段定义](../../DATASET.md)*
