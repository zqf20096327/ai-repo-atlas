# IvanMurzak/Unreal-MCP

⭐ 66 · C++ · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/IvanMurzak/Unreal-MCP) · [官网](https://ai-game.dev) · 个人维护 · 中文 README

**让 AI agent 检查并驱动 Unreal 编辑器的 MCP 插件**

由 C++ 编辑器插件、.NET sidecar（unreal-mcp-bridge）与 unreal-mcp-cli 组成的 MCP 接入层：AI agent 通过 MCP 协议经云端 ai-game.dev 或本地 gamedev-mcp-server 连接 Unreal Editor，可生成/编译 C++ 与 Blueprint、用 RQL 查改 actor 与资产、执行编辑器 Python、截图自查。要求 UE 5.5–5.8 与 C++ 项目（Fab 预编译版除外），Windows/macOS 有发布测试，Linux x64 仅有构建。支持本地 token 认证与云中继两种模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++/Blueprint 的编写与编译循环，结构化错误回传给 agent 修复
- RQL 数据层查改 actor、资产与关卡，配套 rql-schema 与技能文件生成
- viewport/相机截图供 agent 检查结果，可运行编辑器 Python
- 云端 ai-game.dev 与本地自托管 MCP server 双模式，CLI 一键配置 agent

## 适用场景

- 用自然语言让 agent 搭建关卡、生成并编译 C++ 类
- 让 agent 编辑 Blueprint 并自动修复编译错误
- 离线/内网环境下本地驱动 Unreal 编辑器做 CI 或私有项目开发

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Unreal MCP — let Claude, Cursor, Copilot or any MCP agent inspect and drive the Unreal Editor
> L20: **Unreal MCP** (AI Game Developer for Unreal) connects any MCP-aware AI agent to the **Unreal Editor**. Ask in plai
> L39: ✅ **Cloud or local** — `ai-game.dev` out of the box, or a self-hosted `gamedev-mcp-server`

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/Unreal-MCP 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-29", "2026-12-03", "2026-12-07"]
    y-axis "stars" 50 --> 67
    line [51, 57, 58, 60, 61, 63, 64, 65, 66, 66]
```

2026-11-07 51 → 2026-12-07 66（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b2530fdd821e` · [字段定义](../../DATASET.md)*
