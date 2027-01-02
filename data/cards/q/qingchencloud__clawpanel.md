# qingchencloud/clawpanel

⭐ 2,928 · JavaScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/qingchencloud/clawpanel) · [官网](https://claw.qt.cool) · 组织维护 · 中文 README

**AI CLI 与 Agent 工具的统一控制中心与本地智能路由**

基于 Tauri v2 桌面端（Rust）与 Node.js Headless Web 端双运行时的 AI 工具管理面板：统一纳管 28 款 AI CLI/IDE/Agent 与 5 个受管引擎（OpenClaw、Hermes Agent、DeepSeek Harness、OpenCode、Pi），提供工具的安装/升级/卸载生命周期管理、MCP/Prompts/Skills 跨工具共享分发、四协议 SSE 互转的本地路由与熔断故障转移、用量费用看板与会话浏览器。配置写入前留存 SHA-256 快照支持回滚。桌面安装包覆盖 macOS/Windows/Linux，Web 版支持 Docker 与 ARM64 开发板部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一纳管 28 款 AI CLI/IDE/Agent 并提供安装/升级/卸载生命周期管理
- Anthropic/OpenAI/Gemini 等四协议 SSE 互转与 3 态熔断故障转移
- MCP 服务器、Prompts、Skills 跨工具矩阵分发与 SHA-256 快照回滚
- 桌面端与 Web 端共享 84 个命令契约与 SQLite WAL 状态库

## 适用场景

- 在一处安装、升级、切换多个 AI Coding CLI 工具
- 在本地把多个协议的模型线路做路由与故障转移
- 跨多个 AI 工具共享 MCP 服务器与 Prompts 配置
- 在 Linux 服务器或 ARM64 开发板上用 Web 版管理 Agent

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: **ClawPanel v1.0** 是面向 AI Coding CLI、IDE 与 Agent 的 **Switch-First 统一控制中心、本地智能路由与全生命周期运维台**。在一个界面内统一纳管 **28 款主流 AI 工
> L40: - **四协议全流式 SSE 互转**：支持 **Anthropic Messages / OpenAI Completions / OpenAI Responses / Google Gemini** 四大协议双向互转、请求纠偏
> L57: ### 6. 🖥️ 跨平台双运行时（零漂移）

## 星数曲线

```mermaid
xychart-beta
    title "qingchencloud/clawpanel 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2923 --> 2932
    line [2931, 2928, 2926, 2927, 2925, 2926, 2927, 2928, 2927, 2925, 2924, 2926, 2927, 2928, 2929, 2928, 2928]
```

2026-12-04 2,931 → 2027-01-02 2,928（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `770aed0212a7` · [字段定义](../../DATASET.md)*
