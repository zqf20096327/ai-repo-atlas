# proyecto26/notebooklm-ai-plugin

⭐ 71 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/proyecto26/notebooklm-ai-plugin) · 组织维护

**让 AI Agent 操作 Google NotebookLM 的技能插件**

以 Agent Skills/Claude Code 插件形式发布的技能包，安装在 .claude/skills/ 目录后，由 Claude Code、OpenClaw 等可执行 shell 命令的 Agent 触发，通过自然语言指令调用 Google NotebookLM：与笔记本 AI 对话、管理来源（URL/YouTube/文件/文本）、运行快/深度网络检索、管理笔记，并生成幻灯片、音频/视频概述、思维导图、闪卡、测验、信息图、漫画、报告等 9 类产物。架构上先用 Chrome DevTools Protocol 完成 Google 登录并缓存 Cookie，之后直接走 batchexecute RPC，免浏览器开销。限制包括流式媒体需手动下载、RPC 方法 ID 可能随 Google 变更失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成 9 类产物：PDF/PPTX 幻灯片、M4A 音频、MP4 视频、思维导图、闪卡、测验、信息图、漫画、报告
- 混合架构：CDP 完成一次认证，后续操作走 batchexecute RPC 直连
- 来源管理支持 URL、YouTube 字幕、多格式文件上传与粘贴文本
- 遵循 Agent Plugins v1.0.0 打包标准与 Agent Skills 规范，兼容 Claude Code 原生清单

## 适用场景

- 在终端用自然语言让 Agent 为笔记本生成学习指南或幻灯片
- 把网页、YouTube 视频和本地文件批量导入 NotebookLM 笔记本
- 跑深度网络检索并自动把结果导入笔记本
- 为课程材料批量生成闪卡与测验

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L8: **Bring the full Google NotebookLM experience to Claude Code, OpenClaw and any other AI agents that execute shell co
> L16: This plugin follows the Agent Plugins v1.0.0 packaging standard
> L205: **Hybrid approach:** Chrome DevTools Protocol (CDP) handles Google authentication once, then all operations use di

## 星数曲线

```mermaid
xychart-beta
    title "proyecto26/notebooklm-ai-plugin 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 65 --> 72
    line [66, 68, 69, 68, 69, 70, 71, 71]
```

2026-11-18 66 → 2026-12-17 71（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `321be4070949` · [字段定义](../../DATASET.md)*
