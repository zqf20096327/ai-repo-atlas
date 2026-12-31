# PyModel/antigravity-mcp

⭐ 176 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/PyModel/antigravity-mcp) · [官网](https://github.com/PyModel/antigravity-mcp#install) · 组织维护

**把 Pi/OpenCode/Codex/Claude Code 等编码代理接入 Antigravity 模型的 MCP 桥接服务器**

一个本地 MCP stdio 服务器，将用户的编码代理（Pi、OpenCode、Codex、Claude Code 等支持 MCP 的客户端）通过已认证的 Antigravity CLI（agy）委托任务到 Gemini 等模型。主机保留自身模型与工作流，桥接侧负责解析模型 ID、保留会话、上报用量与部分失败诊断、按字符上限截断返回。提供模型路由（Gemini 4 优先、旧版回退）、set_model 固定、follow_up 续话，以及 Claude Code 原生插件与 /agy 实时监控面板。要求 macOS/Linux（Windows 实验性）、Node.js 20+，订阅/API/积分三种计费方式各自独立。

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

- 通过本地 MCP stdio 服务器把四类编码代理接入 Antigravity CLI（agy）
- 模型路由：Gemini 4 优先、legacy Gemini 3 回退，set_model 固定指定 ID
- 可续接会话（follow_up）与用量/失败诊断回报，输出按 AGY_MAX_OUTPUT_CHARS 截断
- Claude Code 一键插件安装与 /agy 实时监控面板

## 适用场景

- 在 Claude Code/Codex 中把研究、代码评审、实现任务委托给 Gemini 模型
- 按任务难度在不同 effort 档位的模型间路由并固定所选模型
- 大源码留在委托会话内，主机只接收提炼后的结果

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Connect your coding agent to Antigravity models for research, code review, and implementation.** Use Pi, OpenCode
> L113:  Pi, OpenCode, Codex, or Claude Code connects through Antigravity MCP to an available AGY model such as Gemini 4 N

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/antigravity-mcp 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 191
    line [17, 33, 38, 39, 42, 44, 43, 46, 147, 151, 150, 154, 155, 156, 157, 169, 168, 169, 170, 171, 172, 173, 176, 176]
```

2026-12-02 17 → 2026-12-31 176（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7233ac88daf7` · [字段定义](../../DATASET.md)*
