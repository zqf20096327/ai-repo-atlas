# yalosaws/Asctrl

⭐ 3 · Rust · MIT · 推送 2026-12-01 · [GitHub](https://github.com/yalosaws/Asctrl) · 个人维护 · 中文 README

**让任意 AI agent 经 MCP/HTTP 操控 Windows 电脑的框架**

Asctrl 是面向 AI agent 的 computer-use 框架，由 Windows 驱动（读取 UI Automation 控件、浏览器内容与截图，执行点击/输入/表单/序列操作）与控制器组成，通过 MCP stdio、Streamable HTTP 或 JSON-lines 子进程接入任意 agent。支持自托管 relay 的六位码远程配对，TLS 传输，桌面 orb 显示会话、审计日志与 ASCTRL_TOOLS_DENY 工具黑名单。要求 Windows x64 交互桌面与 WebView2；本机操作默认为本地优先。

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

- 五种工具（connect/query/act/exec/resume）覆盖全部操作
- 计划与 JavaScript 程序在驱动端运行，减少每步模型往返
- 自托管 relay 六位码远程配对，TLS 传输
- 成功的程序可保存为 skill 在本机复用

## 适用场景

- 让 agent 自动操作 Windows 桌面应用与浏览器完成任务
- 远程配对一台 Windows PC 交由 agent 操控
- 用自建 relay 替代第三方云做远程控制

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Asctrl is a computer-use framework for any AI agent.** Plug it into the agent you already use, over MCP, Streamab
> L17: - **Works with any agent.** Claude Code, any other MCP client, a hosted agent over Streamable HTTP (access keys or 
> L37: |Controller|`src/console/`|Exposes the five tools over MCP stdio, JSON lines, or Streamable HTTP with access keys a

## 星数曲线

```mermaid
xychart-beta
    title "yalosaws/Asctrl 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `328eb6e2da42` · [字段定义](../../DATASET.md)*
