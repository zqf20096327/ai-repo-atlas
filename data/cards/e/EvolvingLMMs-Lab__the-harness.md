# EvolvingLMMs-Lab/the-harness

⭐ 250 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/EvolvingLMMs-Lab/the-harness) · [官网](https://ghostbot.lmms-lab.com) · 组织维护 · 中文 README

**常驻自主 Agent 运行框架：本地记忆、技能与自动化**

由 LMMs-Lab 开发的自主智能体框架（Ghost Bot 运行于 The Harness）：以事件驱动的四层架构（语言模型按需推理、本地技能/策略、Git 行为树反应层、worker 安全层）实现常驻运行，重复任务编译为零 token 本地规则；支持持久记忆、自建技能、日历自动化，通过 ACP 委托给 Claude Code、Codex 等编码代理，或接入云/本地 LLM。提供桌面安装包、npm/pip 安装的 CLI，MIT 许可，含权限、审批与预算上限等边界控制。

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

- 已知事件命中本地反应层与自测技能，0 token 处理重复任务
- 可复用 Claude Code/Codex/Gemini CLI 现有登录，无需 API key 即可启动
- 四层架构：行为树反应层、自建技能库、按需调用模型、worker 强制安全层
- 以官方包形式按需安装浏览器、电脑、GitHub、飞书、QQ 等环境与通道

## 适用场景

- 让常驻 Agent 自动处理 GitHub 通知、邮件与群消息等事件流
- 把重复性任务沉淀为本地技能，减少每次调用 LLM 的开销
- 通过 ACP 在 Zed 等编辑器中把 Harness 作为代理接入
- 在本地 GPU 上部署运行 Qwen3-VL 等模型服务

## 场景标签

`Agent 记忆` `浏览器自动化` `GUI 自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Ghost Bot on The Harness : persistent memory, self-built skills, and local automation with Claude Code , Codex , o
> L56: - **`0 API keys` needed with coding agents:** Delegate to or run under Claude Code, Codex, Cursor, Gemini CLI, or A
> L70: Ghost Bot runs on The Harness's four-layer architecture. A shared `tick` coordinates the four layers without callin

## 星数曲线

```mermaid
xychart-beta
    title "EvolvingLMMs-Lab/the-harness 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 188 --> 255
    line [193, 209, 210, 216, 221, 227, 232, 233, 235, 237, 238, 245, 250]
```

2026-12-10 193 → 2026-12-26 250（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e3a975ad2467` · [字段定义](../../DATASET.md)*
