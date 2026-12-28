# easyeda/eext-run-api-gateway

⭐ 163 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/easyeda/eext-run-api-gateway) · 组织维护 · 中文 README

**给 AI 编程工具桥接嘉立创EDA工程的 MCP/API 网关扩展**

嘉立创EDA专业版的 .eext 扩展：在本地 127.0.0.1 启动桥接服务，通过 MCP（HTTP / stdio）或 CLI 命令向 Trae、Codex、Claude Code 等支持 MCP 的 AI 工具暴露 eda_* 工具集，使 Agent 能读取与修改当前 EDA 工程、执行 DRC、导出 BOM/Gerber/STEP、检索元件库及发起下单。支持多窗口定向、令牌鉴权与配对码；官方建议客户端环境优先用本地 CLI/MCP 方式替代本扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 12 类 MCP 工具（工程/原理图/PCB/DRC/导出/下单等）
- 支持 MCP HTTP、stdio 转发与 CLI 三种接入方式
- 自带 AGENT-SETUP.md，Agent 可自助完成安装与 MCP 注册
- 仅监听 127.0.0.1，Bearer 令牌与配对码鉴权

## 适用场景

- 在 Claude Code / Cursor 里用自然语言操作 EDA 工程并导出 BOM
- 让 Agent 自动布线、重建覆铜并运行 DRC 检查
- 公司禁用 MCP 时用 CLI 模式调用同一套 eda_* 工具

## 场景标签

 · 领域:EDA 工具链/AI 工具接入

## 证据(README 行号)

> L5: 让嘉立创EDA专业版（EasyEDA Pro）和你自己的 AI 工具连起来。你在 Trae、WorkBuddy、Codex、Claude Code 等 AI 里说人话，它就能读取和修改当前 EDA 工程。
> L17: 4. V2 支持 MCP（HTTP / stdio）和 CLI 两种接入方式；桥接服务可由 Agent 自动在后台拉起，停止时运行 `stop.bat` / `stop.sh`（或关闭 `start-gateway.bat` 窗口
> L170: - 桥接不做审批、不做权限模式；拿到 MCP 令牌的 Agent 可以调用全部 EDA 接口。

## 星数曲线

```mermaid
xychart-beta
    title "easyeda/eext-run-api-gateway 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 133 --> 165
    line [135, 137, 139, 140, 142, 145, 147, 150, 151, 152, 156, 157, 158, 159, 160, 161, 163]
```

2026-11-29 135 → 2026-12-28 163（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0ea27f5830d6` · [字段定义](../../DATASET.md)*
