# kevinpbuckley/VibeUE

⭐ 855 · C++ · MIT · 推送 2026-12-13 · [GitHub](https://github.com/kevinpbuckley/VibeUE) · [官网](https://www.vibeue.com) · 个人维护

**为 UE5.9 MCP 与 AI 工具集扩展编辑器能力的插件**

VibeUE 是面向 Unreal Engine 5.9 的 MCP 扩展插件：接入引擎内置的 MCP server 与 ToolsetRegistry，把地形、植被、动画、Niagara、StateTree 绑定、性能剖析等引擎自带工具集未覆盖的编辑器能力注册为 AI 可调用工具，并经 Unreal 原生 AgentSkill 系统提供 34 个 markdown 技能包。任何支持 MCP 的 agent（如 Claude Code、Cursor）可经引擎标准 MCP 端点驱动编辑器。要求先启用引擎原生 Unreal MCP 插件并启动 MCP server，以 UE 项目插件形式通过 git clone 安装，需 Unreal Engine 5.9+ 与 Git。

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

- 把地形/植被/动画/Niagara/StateTree 等编辑器能力注册为 MCP 可调用工具
- 34 个 markdown 技能包经 Unreal 原生 AgentSkill 系统按需加载
- 性能剖析：读取 .utrace 与日志返回性能摘要、独立进程剖析等
- 服务方法同时为 BlueprintCallable，可从 Python 以 unreal.<Name>Service.<method>() 调用

## 适用场景

- 用 MCP agent 雕刻地形、生成真实世界 GPS 地形数据
- 让 agent 编写 SoundCue、Niagara 特效与动画资源
- 在 agent 会话中分析 .utrace 追踪文件定位帧率问题
- 用 agent 安全地移动/重命名资产并校验重定向

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: **VibeUE is the MCP Expansion + AI Editor Toolset for Unreal Engine 5.9+.** Unreal 5.8 added a
> L23: Unreal's native `AgentSkill` system. Any MCP-capable agent (Claude Code, Cursor, Copilot, …) drives
> L135: 1. **Toolsets** (`ToolsetRegistry`) — VibeUE's services register as `UToolsetDefinition`s, so their

## 星数曲线

```mermaid
xychart-beta
    title "kevinpbuckley/VibeUE 星数(近 17 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 836 --> 856
    line [837, 839, 841, 843, 842, 844, 845, 844, 845, 847, 849, 847, 849, 852, 853, 855, 855]
```

2026-11-15 837 → 2026-12-14 855（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `961e5a789e82` · [字段定义](../../DATASET.md)*
