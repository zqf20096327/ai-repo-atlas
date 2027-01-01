# 860530hp-cyber/Win7-Browser-Agent

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/860530hp-cyber/Win7-Browser-Agent) · 个人维护 · 中文 README

**面向 Windows 7/Chrome 109 的纯浏览器端 MV3 AI 网页代理扩展**

一个零依赖的 Manifest V3 Chrome 扩展（98.38 KB，35 个模块文件），把 Chrome 109（Windows 7 最终官方版本）及 Chromium 88+ 浏览器变成 AI 工作台与网页自动化代理。LLM 请求、模型自动发现、Function Calling 循环、跨域 iframe DOM 操作均在浏览器 Service Worker 内完成，无需 Python/Node 后端。提供 Chat（纯对话）与 Control（浏览器自动化，11 个工具）双模式、自定义 @skills、多会话本地持久化、Monaco/CodeMirror/Ace 原生编辑器读写，以及中英文自动切换界面。安装方式为下载 Release 压缩包后在 chrome://extensions 加载已解压扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零外部依赖的纯浏览器 MV3 扩展，兼容 Chrome 109（避免 Chrome 114+/116+ API）
- Control 模式提供 11 个浏览器自动化工具与跨域 iframe 穿透
- 自动模型发现（/models 与 Ollama /api/tags 回退），本地 Ollama 可免 API key
- 自定义 @skills CRUD 与自然语言自动标签页路由

## 适用场景

- 在 Windows 7 老旧环境中用自然语言控制浏览器完成网页任务
- 在网页内置 Monaco/CodeMirror/Ace 编辑器中用 AI 读写代码
- 配置本地 Ollama 端点进行离线对话与自动化

## 场景标签

`浏览器自动化` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L13: > **Turn Chrome 109 on Windows 7 (and any Chromium 88+ browser) into a Codex-style All-in-One AI workbench & autono
> L15: **Win7-Browser-Agent (`TabAgent-Lite`)** is an open-source, pure-browser AI workbench and web automation agent engi
> L17: Most modern Chrome AI extensions break immediately on Windows 7 because they rely on newer Manifest V3 APIs such as

## 星数曲线

```mermaid
xychart-beta
    title "860530hp-cyber/Win7-Browser-Agent 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1797caa876e3` · [字段定义](../../DATASET.md)*
