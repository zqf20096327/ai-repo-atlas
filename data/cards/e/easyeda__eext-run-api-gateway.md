# easyeda/eext-run-api-gateway

⭐ 156 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/easyeda/eext-run-api-gateway) · 组织维护 · 中文 README

**嘉立创EDA专业版扩展：让 AI 编程工具通过 MCP 操作 EDA 工程**

嘉立创EDA专业版的扩展，提供 MCP Streamable HTTP 桥接服务（端口 49800–49809），使 Trae、Codex、Claude Code 等 AI 工具能读取和修改当前 EDA 工程。V2 由 WebSocket 改为 MCP 桥接，自带 easyeda-gateway 技能，需手动启动/关闭。提供 eda_project/eda_pcb/eda_schematic/eda_check/eda_export/eda_order 等 MCP 工具，覆盖建工程、布线布铜、DRC、导出 BOM/Gerber 与下单。插件不保存模型账号，写操作审批交由 AI 工具侧管理；服务仅监听 127.0.0.1，需 Bearer 令牌。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MCP（HTTP 与 stdio 转发）桥接 AI 工具与 EasyEDA Pro
- 提供 eda_* 系列语义工具：工程、库、PCB、原理图、DRC、导出、下单
- 支持 Agent 通过 AGENT-SETUP.md 自助完成安装与 MCP 注册
- 服务仅监听 127.0.0.1，带 Bearer 令牌与配对码机制

## 适用场景

- 在 Claude Code / Codex 等工具里用自然语言操作 EDA 工程
- 让 AI 执行 DRC、布线、导出 Gerber/BOM 等流程
- 通过 AI 完成 PCB 下单与元件查询

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: 让嘉立创EDA专业版（EasyEDA Pro）和你自己的 AI 工具连起来。你在 Trae、WorkBuddy、Codex、Claude Code 等 AI 里说人话，它就能读取和修改当前 EDA 工程。
> L127:                     │        MCP Streamable HTTP            │  HTTP 或 stdio 转发
> L166: ## MCP 工具

## 星数曲线

```mermaid
xychart-beta
    title "easyeda/eext-run-api-gateway 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 121 --> 159
    line [124, 127, 131, 132, 134, 135, 137, 139, 140, 142, 145, 147, 150, 151, 152, 156]
```

2026-11-23 124 → 2026-12-22 156（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `212b6a50cdcb` · [字段定义](../../DATASET.md)*
