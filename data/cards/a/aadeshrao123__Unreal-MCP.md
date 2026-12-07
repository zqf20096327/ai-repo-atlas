# aadeshrao123/Unreal-MCP

⭐ 41 · C++ · MPL-2.0 · 推送 2026-11-03 · [GitHub](https://github.com/aadeshrao123/Unreal-MCP) · [官网](https://codefizz.dev) · 个人维护

**让 MCP 客户端直接控制 Unreal Engine 5 编辑器的桥接工具**

由编辑器内运行的 C++ 插件通过 TCP 暴露 288 条命令，社区版覆盖 15 个类别：资源管理、蓝图、材质图、数据表、Actor/关卡、Enhanced Input、UMG、Niagara VFX、StateTree、Mass Config trait、性能剖析等。提供两种入口：npm 分发的单二进制 CLI（经 Bash 配合 Claude Code）与 pip 分发的 MCP 服务器（stdio 协议），后者为 Claude Code、Cursor、Windsurf、VS Code、Gemini CLI、Rider、Zed、Amazon Q 提供配置说明。要求 UE 5.3+（MCP 路径注明 5.7）与 Python 3.10+，插件需自行克隆编译；Command Rig、PCG、Sequencer 等不在社区版范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 288 条命令、15 类别，经 TCP 与编辑器内 C++ 插件通信
- CLI（npm 单二进制，无 Python 依赖）与 MCP 服务器（pip）两种使用方式
- 覆盖蓝图图编辑、材质图构建、Niagara 96 条命令、StateTree 33 条命令
- 为 8 种 AI 工具/客户端提供 MCP 配置示例与自动配置脚本

## 适用场景

- 在 Claude Code/Cursor 里用自然语言搭蓝图、材质与 Niagara 特效
- 用命令行批量管理资产、数据表与 Actor
- 录制 .utrace 并做性能剖析分析

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Control the Unreal Engine 5 editor from Claude Code, Cursor, Windsurf, or any MCP client.**
> L101: The C++ plugin runs inside the editor and exposes 288 commands over TCP. The CLI and MCP server are two different 
> L65: |**Works with**|Claude Code (via Bash)|Claude Code, Cursor, Windsurf, VS Code, Gemini CLI, Rider, Zed, Amazon Q|

## 星数曲线

```mermaid
xychart-beta
    title "aadeshrao123/Unreal-MCP 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-03", "2026-12-07"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-11-07 39 → 2026-12-07 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a7cc8a3793fd` · [字段定义](../../DATASET.md)*
