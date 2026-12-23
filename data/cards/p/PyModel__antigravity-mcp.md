# PyModel/antigravity-mcp

⭐ 169 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/PyModel/antigravity-mcp) · [官网](https://github.com/PyModel/antigravity-mcp#install) · 组织维护

**把 Pi/OpenCode/Codex/Claude Code 通过 MCP 接入 Gemini 的桥接服务器**

一个本地 MCP stdio 服务器，把编码代理主机的委派任务经已认证的 Antigravity CLI（agy）转发到账号可用清单中的 Gemini 等模型；主机保留自身模型与工作流，委派任务返回结果、用量与会话元数据，follow_up 可续接会话。提供 set_model 固定模型、按 agy models 实时清单自动选路、输出字符上限，并附 Claude Code 插件与 /agy 实时监控面板。要求 macOS/Linux，Windows 为实验性；依赖 Node.js 20+ 与已认证的 agy CLI，模型访问与计费走 AGY 账号体系。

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

- 通过本地 MCP stdio 服务器向 Pi、OpenCode、Codex、Claude Code 提供 Gemini 委派通道
- 按 agy models 实时清单解析模型 ID，Gemini 4 优先、旧版 Flash/Pro 回退，可 set_model 固定
- 可恢复会话：follow_up 续接同一 AGY 会话，返回用量与部分失败诊断
- Claude Code 插件一步注册 MCP 服务器并启用 /agy 实时监控

## 适用场景

- 在 Claude Code 里把研究、代码审查类任务委派给 Gemini 模型
- 多个编码代理共享同一套 AGY 账号与模型路由
- 长任务中断后通过 follow_up 在原会话继续追问

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Connect your coding agent to Antigravity models for research, code review, and implementation.** Use Pi, OpenCode
> L141: - macOS or Linux, with a coding-agent host that supports local MCP stdio (serves **MCP `2026-07-28`** with `server
> L143: - **Node.js 20+** (Node.js 24 recommended, matching CI). The server builds on `@modelcontextprotocol/server` v2 wi

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/antigravity-mcp 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 184
    line [15, 16, 17, 33, 38, 39, 42, 44, 43, 46, 147, 151, 150, 154, 155, 156, 157, 169, 168, 169]
```

2026-11-24 15 → 2026-12-23 169（+154）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e228b032cde3` · [字段定义](../../DATASET.md)*
