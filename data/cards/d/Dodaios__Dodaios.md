# Dodaios/Dodaios

⭐ 477 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Dodaios/Dodaios) · [官网](https://dodaios.ai) · 个人维护 · 中文 README

**本地桌面 AI 助手工作区：语音指挥多个编码代理并行工作**

开源桌面应用，将 9 个编码代理（Claude Code、Codex 等）、工具与文档集成在同一工作区内，用户通过语音或文字向一个助手下达目标，助手撰写任务简报、在隔离 Git worktree 中并行运行代理并核对每条指令的执行结果。核心机制包括：不可编辑的 judge 内核基于用户历史工作测量自身改动（自称不训练模型）、自建课程发现重复任务、技能库沉淀技能与例程。数据与内存以文件形式留在本地计算机，支持 Windows/macOS/Linux，Apache 2.0 许可，无账号与付费层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 9 个编码代理撰写简报并并行运行，本地或经 SSH，2-8 个代理成组协作
- 对每条代理指令输出判定：运行结果、是否削弱检查项、改动是否落地
- 自改进由不可编辑的 judge 内核把关：24 项提议中否决 20 项，附离线基准可复现
- 唤醒词语音与任意应用听写（可本地无 API key）、48 插件、任意 MCP 服务器、文档/幻灯/白板

## 适用场景

- 在一个桌面应用里同时指挥多个编码代理并查看判定报告
- 用语音或听写与助手交互，跨设备（手机网页/Telegram/Slack）继续对话
- 使用已有的订阅和 API key（或本地 Ollama 模型）接入各模型服务
- 让助手识别重复性工作并生成技能、例程或后台代理以减少重复操作

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L9:  The open-source desktop app with a voice-controlled, self-improving AI agent.
> L103: |**Directs coding agents**|Writes briefs for **9 coding agents**, runs them side by side locally or over SSH, chec
> L114: Say or type what you want built. Dodaios writes the brief, starts coding agents in parallel in a built-in Agentic 

## 星数曲线

```mermaid
xychart-beta
    title "Dodaios/Dodaios 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 228 --> 499
    line [307, 313, 250, 345, 360, 361, 365, 371, 377, 386, 389, 404, 421, 437, 445, 449, 453, 455, 459, 460, 462, 465, 469, 473, 475, 477]
```

2026-11-01 307 → 2026-12-04 477（+170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e368d93f9f45` · [字段定义](../../DATASET.md)*
