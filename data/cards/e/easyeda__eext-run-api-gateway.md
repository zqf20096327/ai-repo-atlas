# easyeda/eext-run-api-gateway

⭐ 157 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/easyeda/eext-run-api-gateway) · 组织维护 · 中文 README

**嘉立创EDA扩展：把AI编程工具接入EDA工程操作**

嘉立创EDA专业版的 .eext 扩展，通过 WebSocket/HTTP 桥接与 MCP 协议将 EDA 工程暴露给支持 MCP 的 AI 工具（Trae、Codex、Claude Code 等）。提供 eda_project、eda_pcb、eda_schematic、eda_check、eda_export 等 MCP 工具集，Agent 可读取/修改工程、运行 DRC、导出 BOM/Gerber、发起下单。安装流程为导入扩展→导出服务包→发送提示词让 Agent 自助配置；服务仅监听 127.0.0.1，Bearer 令牌鉴权；桌面客户端官方推荐改用本地 CLI/MCP 桥接方式。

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

- 提供 11 类 MCP 工具（工程/库/PCB/原理图/检查/导出/下单等）
- 支持 HTTP MCP 与 stdio 转发两种接入方式，自动生成客户端配置
- 内置 SKILL 与 AGENT-SETUP.md，Agent 可自助完成安装与 MCP 注册
- 仅监听 127.0.0.1，Bearer 令牌与配对码鉴权

## 适用场景

- 在 Claude Code 等工具里用自然语言操作 EDA 工程与运行 DRC
- 让 Agent 自动化导出 BOM、Gerber、坐标文件
- 通过 Agent 查询立创库器件并绑定封装与 3D 模型
- 批量调整 PCB 布局并自动重建覆铜

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: 让嘉立创EDA专业版（EasyEDA Pro）和你自己的 AI 工具连起来。你在 Trae、WorkBuddy、Codex、Claude Code 等 AI 里说人话，它就能读取和修改当前 EDA 工程。
> L74: Agent 会按 `AGENT-SETUP.md` 完成：复制服务、安装 `easyeda-gateway` 技能、注册 MCP 工具并启动服务。
> L130:                     │        MCP Streamable HTTP            │  HTTP 或 stdio 转发

## 星数曲线

```mermaid
xychart-beta
    title "easyeda/eext-run-api-gateway 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 121 --> 160
    line [124, 127, 131, 132, 134, 135, 137, 139, 140, 142, 145, 147, 150, 151, 152, 156, 157]
```

2026-11-24 124 → 2026-12-23 157（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1a9152a9e81c` · [字段定义](../../DATASET.md)*
