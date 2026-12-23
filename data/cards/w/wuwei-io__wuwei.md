# wuwei-io/wuwei

⭐ 14 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/wuwei-io/wuwei) · [官网](https://wuweiai.io) · 组织维护 · 中文 README

**本地优先的开源 AI 编码 agent 桌面客户端，替代 Claude Code/Cursor**

一个 Electron 桌面应用与终端 TUI 形式的 AI agent 客户端：输入一句话目标后读取/写入文件、编辑代码、运行命令并搜索网页完成任务，每步写入与命令执行都有权限提示确认。架构为自建 agent 主循环加工具执行层，模型接入支持 BYOK 直连或 Wuwei 托管网关，可在 Claude、OpenAI 兼容端点、本地 vLLM/Ollama 与中国模型间一键切换。内置本地知识网络 Brain（托管/会员功能）用于按需召回项目知识子图；长任务上下文超阈值时自动压缩为摘要。MIT 许可，提供安装包下载与源码运行两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话目标驱动：读/写文件、编辑代码、运行命令，全程权限提示
- 多后端一键切换：Claude、OpenAI 兼容端点、本地 vLLM/Ollama、中国模型
- 本地 Brain 知识网络：brain_recall/brain_learn 按需召回概念子图以节省 token
- 上下文超阈值自动压缩历史并保留最近对话轮次

## 适用场景

- 在本地终端或桌面端让 agent 完成代码编辑与命令执行任务
- 无 VPN 环境下直连中国模型进行编码辅助
- 通过本地知识网络沉淀与召回项目部署、环境类知识

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: Wuwei is an **AI agent** — not autocomplete, not a chat box. At its core: a **large language model + a tool-executi
> L44: Interface (TUI / GUI) → self-built agent main loop → tool execution (with permission prompts) ↔ model backend.

## 星数曲线

```mermaid
xychart-beta
    title "wuwei-io/wuwei 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-14 11 → 2026-12-23 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `4b972bf331f3` · [字段定义](../../DATASET.md)*
