# easyeda/eext-run-api-gateway

⭐ 160 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/easyeda/eext-run-api-gateway) · 组织维护 · 中文 README

**给嘉立创EDA专业版与 MCP AI 编程工具之间提供 WebSocket/MCP 桥接网关**

嘉立创EDA专业版（EasyEDA Pro）扩展，把 EDA 工程暴露为一组 eda_* MCP 工具，供 Trae、Claude Code、Cursor 等支持 MCP 或 CLI 的 AI 编程工具调用，实现对工程的读取与修改（放置/移动元件、布线、DRC、导出 BOM/Gerber、下单等）。V2 支持三种接入：HTTP MCP、stdio 转发、本地 CLI（bridge.mjs），桥接服务可由 Agent 读取 AGENT-SETUP.md 自动安装与拉起；仅监听 127.0.0.1 并用 Bearer 令牌鉴权，不做审批与权限控制；浏览器版无系统接口时部分能力受限，官方建议客户端用户优先使用本地 CLI/MCP 方案。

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

- 提供 eda_project/eda_pcb/eda_schematic/eda_check/eda_export 等 10 组 MCP 语义工具
- 支持 HTTP MCP、stdio 转发与 CLI 三种接入方式，服务可由 Agent 自动后台拉起
- 自带 easyeda-gateway 技能，Agent 读取 AGENT-SETUP.md 自助完成安装与 MCP 注册
- 服务仅监听 127.0.0.1，Bearer 令牌鉴权；语义工具内置版本探测与 v3.2 降级

## 适用场景

- 在 Claude Code / Cursor 里用自然语言操作 EDA 工程并执行 DRC
- 让 AI 批量查询立创元件库、绑定封装与 3D 模型
- 通过对话导出 BOM、Gerber、坐标文件或发起 PCB/SMT 下单
- 公司环境禁 MCP 时用 CLI 模式调用同一套 eda_* 工具

## 场景标签

 · 领域:EDA 工具/开发工具链

## 证据(README 行号)

> L1: # Run API Gateway
> L152:                     │        MCP Streamable HTTP            │  HTTP 或 stdio 转发
> L204: ## MCP 工具

## 星数曲线

```mermaid
xychart-beta
    title "easyeda/eext-run-api-gateway 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 130 --> 162
    line [132, 134, 135, 137, 139, 140, 142, 145, 147, 150, 151, 152, 156, 157, 158, 159, 160]
```

2026-11-27 132 → 2026-12-26 160（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `40a8d1ffc0e3` · [字段定义](../../DATASET.md)*
