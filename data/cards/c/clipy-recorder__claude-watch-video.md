# clipy-recorder/claude-watch-video

⭐ 928 · PowerShell · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/clipy-recorder/claude-watch-video) · [官网](https://clipy.online/ai-watch-videos) · 组织维护

**给 Claude Code 等 agent 加 /watch 命令看视频并带时间戳回答**

为 Claude Code 提供 /watch 命令的插件安装套件：把 YouTube 链接、Loom 链接或本地视频文件转为带时间戳的 transcript（Markdown 格式的 AREC 文件），本地视频用设备端语音模型转写并抽取关键时刻截图，Claude 基于该文本回答并引用可核查的时间戳。安装脚本同时支持 Codex、Cursor、Windsurf、OpenCode 与 Gemini CLI 扩展，无需账号，YouTube 字幕与 Loom transcript 均在本机抓取。插件本体位于 Clipy 仓库，本仓库提供安装器、文档与测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /watch 命令支持 YouTube、Loom 与本地视频文件，回答引用时间戳
- 视频文件在本机用设备端语音模型转写（模型约 104 MB + 引擎约 35 MB）
- 输出 AREC 格式：视频转 Markdown（transcript、关键时刻、截图链接）
- 同一命令可脱离 agent 使用，生成可供任意工具读取的 Markdown

## 适用场景

- 让 Claude 从编码教程视频生成可执行的实现代码
- 从会议录像提取决议与行动项负责人
- 从用户报 bug 的视频定位并复现问题
- 把产品演示视频整理成功能清单

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L35: It is powered by **Clipy**, the open-source, AI-native screen
> L36: recorder (Apache-2.0). This repo is the setup kit: installers, docs and tests. The `/watch` plugin itself lives
> L60: Then **restart Claude Code**. The installer checks for Node.js 18.17+ and Claude Code, adds the Clipy plugin

## 星数曲线

```mermaid
xychart-beta
    title "clipy-recorder/claude-watch-video 星数(近 16 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 1019
    line [10, 20, 62, 88, 99, 429, 436, 437, 473, 501, 528, 709, 775, 789, 827, 928]
```

2026-12-10 10 → 2026-12-26 928（+918）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `65796efa7135` · [字段定义](../../DATASET.md)*
