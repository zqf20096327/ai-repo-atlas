# CoplayDev/unity-mcp

⭐ 17,180 · C# · MIT · 推送 2026-12-29 · [GitHub](https://github.com/CoplayDev/unity-mcp) · [官网](https://coplaydev.github.io/unity-mcp/) · 组织维护

**为游戏开发者提供的 Unity 编辑器 MCP 桥：让 AI 助手操控编辑器**

通过 Model Context Protocol 把 AI 助手（MCP 客户端）接入 Unity Editor 的桥接工具：提供 50 个 MCP 工具入口，覆盖场景与 GameObject 创建、C# 脚本编辑、资产管理、运行测试、性能分析到构建等操作，支持从任意 MCP 客户端以自然语言驱动 Unity。要求 Unity 2021.3 LTS 至 6.x 与 Python 3.10+（经 uv），MIT 许可，支持多 Unity 实例路由、工具分组与远程服务器鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 9.5 天,年发版 64,82 位贡献者
- 涨星:近 1 天 **+43**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 10,518(68 个 release)
- 平台:— · 协议:MCP

## 能力要点

- 50 个 MCP 工具入口，覆盖场景/脚本/资产/测试/构建
- 支持任意 MCP 客户端接入，含自动检测配置流程
- 多 Unity 实例路由与工具分组（vfx/animation/ui/testing 等）
- MIT 许可，提供 v10 迁移与 Roslyn 脚本校验说明

## 适用场景

- 在 Claude Desktop/Cursor 里用自然语言搭建 Unity 场景
- 让 AI 助手批量管理 Unity 资产和编辑 C# 脚本
- 自动化运行测试、性能分析与构建流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8:  Create your Unity apps with LLMs. MCP for Unity bridges AI assistants — Claude, Codex, VS Code, local LLMs, and mor
> L24: Control the Unity Editor in natural language from any MCP client — create scenes & GameObjects, edit C# scripts, ma
> L30: **Requirements:** Unity **2021.3 LTS → 6.x** · Python **3.10+** (via `uv`). Works with **any MCP client** — Claude 

## 星数曲线

```mermaid
xychart-beta
    title "CoplayDev/unity-mcp 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 16194 --> 17269
    line [16283, 16319, 16362, 16399, 16427, 16459, 16483, 16510, 16566, 16594, 16616, 16641, 16662, 16693, 16722, 16772, 16798, 16817, 16847, 16874, 16895, 16932, 16954, 16981, 17030, 17066, 17180]
```

2026-12-01 16,283 → 2026-12-30 17,180（+897）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0cca7ac38a7a` · [字段定义](../../DATASET.md)*
