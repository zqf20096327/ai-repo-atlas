# jkdodin2003/xinje-automation-mcp

⭐ 25 · C# · MIT · 推送 2026-12-26 · [GitHub](https://github.com/jkdodin2003/xinje-automation-mcp) · 个人维护 · 中文 README

**为 AI Agent 提供信捷 PLC/HMI 工程无头生成与编译的 MCP 服务器**

针对信捷 PLC（XDPPro）与 TouchWin 触摸屏的无头 MCP 套件、CLI 与 Agent Skill：不启动厂商图形界面，由 AI Agent 调用 23 个 MCP 工具完成工程创建、梯形图/C/ST 代码读写、交叉编译与校验，输出可直接打开下载的 .xdp 与 .txp 工程。采用 BYOI 架构，仓库不捆绑厂商闭源二进制，运行时自动发现本机已安装的 XDPPro 与 TouchWin 环境。要求 Windows 10/11 与 .NET 8.0 SDK，实体 PLC 在线下载与现场通讯未在项目范围内实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个 stdio JSON-RPC MCP 服务器（PLC 14 工具 + HMI 9 工具）与配套 CLI
- BYOI 架构：零捆绑厂商闭源二进制，自动发现本机 XDPPro/TouchWin 安装
- 调用原厂 STToC/IEC_POU_Translater 与 arm-none-eabi-gcc 执行真实交叉编译
- 支持 555 款 PLC 机型识别与 61 款 HMI 面板模板

## 适用场景

- 让 Claude Code 等 Agent 端到端生成信捷 PLC 工程
- 无界面批量生成与校验 TouchWin 多画面 HMI 工程
- 在 CI 或脚本环境中离线编译检查 PLC 代码

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: **Zero-GUI Headless MCP Suite + AI Skill + CLI for Xinje PLC (`XDPPro`) & TouchWin HMI (`.txp`)**
> L12: 无需启动图形界面、无需模拟键鼠点击，让 AI Agent（Antigravity、Claude Code、Codex、Cursor 等）端到端生成、修改、交叉编译并校验可直接打开下载的 **信捷 PLC 工程（`.xdp`：多分支
> L32:  ├── MCP Server 1: xinje-xdppro (14 Tools, stdio JSON-RPC 2.0 + CLI)

## 星数曲线

```mermaid
xychart-beta
    title "jkdodin2003/xinje-automation-mcp 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 22 --> 26
    line [23, 25, 25]
```

2026-12-27 23 → 2027-01-01 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `27c00fee48a6` · [字段定义](../../DATASET.md)*
