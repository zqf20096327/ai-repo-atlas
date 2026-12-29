# cfanzx/guitarpro8-mcp

⭐ 3 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/cfanzx/guitarpro8-mcp) · 个人维护 · 中文 README

**让 MCP AI Agent 直接读写 Guitar Pro 8 乐谱与导出音频的服务端**

通过进程内 C++17 处理器（Gp8HandM25.dll）调用 Guitar Pro 8 的 GPCore/GPRSE 原生接口，经 Windows Named Pipe 桥接为标准 MCP Streamable HTTP 服务端，提供 38 个工具与 69 项谱面编辑能力，覆盖读谱、写谱、RSE 音色与效果器、无弹窗 WAV 导出。写谱操作进入 GP8 原生 Undo 栈并在工作副本中隔离执行。仅支持 Windows x64 与特定版本 Guitar Pro 8.1.5.31，需用户自备正版宿主；仅提供 HTTP 传输，不内置 stdio。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 38 个 MCP 工具与 69 项谱面编辑能力（含 40 种演奏技巧）
- 零键鼠模拟：直接驱动 GPCore/GPRSE 原生对象模型
- token 精简模式（--compact-schema/--toolset core 与 compact 参数）
- 无弹窗 WAV 导出，支持区间与单轨隔离

## 适用场景

- 让 AI Agent 读取并批量修改 Guitar Pro 乐谱
- AI 编曲工作流中施加演奏技巧与调整 RSE 音色
- 自动导出乐谱片段的 WAV 音频用于听审

## 场景标签

 · 领域:音乐/桌面工具与 AI Agent 基础设施

## 证据(README 行号)

> L12: **让任意支持 MCP（Model Context Protocol）的 AI Agent 直接读写 Guitar Pro 8 乐谱、施加全套演奏技巧、调整 RSE 音色与效果器，并无弹窗导出 WAV 音频。**
> L16: 不同于脆弱的模拟键鼠脚本，本项目通过进程内 C++17 处理器（`Gp8HandM25.dll`）直接调用 Guitar Pro 8 的原生 `GPCore` 与 `GPRSE` 接口，经由 Windows Named Pipe 
> L18: > **通用客户端兼容**：遵循标准 MCP JSON-RPC 2.0 over Streamable HTTP（支持协议版本 `2025-06-18` / `2025-03-26` / `2024-11-05`），不绑定特定客户

## 星数曲线

```mermaid
xychart-beta
    title "cfanzx/guitarpro8-mcp 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `08701a7c8beb` · [字段定义](../../DATASET.md)*
