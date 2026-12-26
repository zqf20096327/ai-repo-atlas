# dalroot/agent-rtl-fix

⭐ 11 · HTML · MIT · 推送 2026-11-06 · [GitHub](https://github.com/dalroot/agent-rtl-fix) · [官网](https://dalroot.github.io/agent-rtl-fix/) · 个人维护

**为 AI 编程代理提供 RTL/LTR 双向文本格式规范与字体规则**

一套面向 AI 编程代理（Antigravity、Cursor、Windsurf、Copilot、Claude Code 等）的 BiDi 排版规则包，解决代理用波斯语、阿拉伯语、乌尔都语、希伯来语回复时括号翻转、路径/URL 倒序、Markdown 表格错乱等渲染问题。核心机制是一条通用格式指令：RTL 回复包裹在 <div dir="rtl"> 中，代码块与路径保持 LTR，零 token 额外开销。提供对话内一句话激活、Windows/Linux/macOS 安装脚本（含 Vazirmatn 字体）与离线安装包，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通用 BiDi 格式规则：RTL 回复包裹 div，代码块强制 LTR
- 支持 7 类 AI 编程代理的规则文件与安装位置对照
- 一行命令安装器：装字体、启用编辑器 BiDi 高亮、注册全局规则
- 零 token 膨胀，保留原生 Markdown 语法

## 适用场景

- 让 Cursor/Claude Code 等代理用波斯语/阿拉伯语正常输出 Markdown
- 修复代理回复中括号翻转与文件路径倒序问题
- 为整个工作区配置始终生效的双向文本规则

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Universal BiDi (RTL/LTR) Formatting Standard & Typography for AI Coding Agents
> L23: **Agent RTL Fix** completely solves this using a lightweight, native BiDi wrapper architecture with zero token bloa
> L55: |AI Coding Agent|Configuration Location|Rule File in this Repo|Setup Action|

## 星数曲线

```mermaid
xychart-beta
    title "dalroot/agent-rtl-fix 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-11-29 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2d13acef2531` · [字段定义](../../DATASET.md)*
