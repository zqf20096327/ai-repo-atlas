# SiyabongaDlamini/YOU

⭐ 5 · TypeScript · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/SiyabongaDlamini/YOU) · [官网](https://github.com/SiyabongaDlamini/YOU/releases/latest) · 个人维护

**本地优先的 9×9 原田方法桌面应用，带语音 AI 助手**

基于 Electron 的 macOS/Windows/Linux 桌面应用，围绕 9×9 原田方法（曼陀罗图）组织目标与习惯执行：81 格直接编辑、每日习惯打卡、三行微日志、365 天热力图与盲点雷达提醒。数据存于单文件 .mmb SQLite 库，支持 AES-256-GCM 加密备份、快照时间回溯与 PNG/SVG/PDF 导出。AI 部分：语音 Agent（⌘K）可自然语言生成整表、编辑格子、打卡、记日志，支持多家 AI API 与本地 Ollama；内置 MCP 服务器提供 25 个读写工具供 Claude/Cursor 等外部 AI 应用操作数据。安装包未签名，首次启动需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9×9 曼陀罗图直接编辑，8 支柱与外圈 3×3 块自动同步
- 内置 MCP 服务器：25 个读写工具、4 资源、3 教练提示词，全本地运行
- 语音 Agent 支持 NVIDIA NIM/OpenAI/Claude/Gemini/Groq/OpenRouter/Ollama 及任意 OpenAI 兼容服务器
- 单文件 .mmb SQLite 库可便携携带，支持加密备份与快照回溯

## 适用场景

- 用原田方法做年度目标拆解与每日习惯打卡
- 通过语音对话让 AI 代为搭建和修改曼陀罗计划
- 把 U 盘里的 .mmb 数据文件带到不同电脑继续使用
- 让 Claude/Cursor 通过 MCP 读写自己的目标与日志数据

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  A calm, paper-crafted, open-source desktop studio for the 9×9 Harada Method (Mandala Chart), daily habit execution,
> L59: - **YOU Agent + Voice Control (`⌘K`)** — Connect **any AI API** (**NVIDIA NIM**, **OpenAI**, **Anthropic Claude**, 
> L64: - **Built-In MCP Server (One-Line Connect for Claude, Cursor & Any AI)** — Give external AI apps full read & write 

## 星数曲线

```mermaid
xychart-beta
    title "SiyabongaDlamini/YOU 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-18 5 → 2026-12-22 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7b3fe659e8f4` · [字段定义](../../DATASET.md)*
