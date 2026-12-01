# sosadly/blockbench-mcp

⭐ 103 · JavaScript · MIT · 推送 2026-11-07 · [GitHub](https://github.com/sosadly/blockbench-mcp) · 个人维护

**让 AI 助手直接操控 Blockbench 建模的 MCP 服务器与插件**

由桥接插件和 MCP 服务器两部分组成：插件在 Blockbench 桌面版内通过 127.0.0.1:8787 的本地 HTTP 端点执行命令，Node 进程通过 stdio 将 Blockbench 暴露为 MCP 工具。提供 86 个工具，覆盖建模、贴图、骨骼绑定、关键帧动画、参考图检索、复杂度审计、截图自检、人工审核门与 glTF 导出。需 Blockbench 桌面版 4.8+、Node.js 18+ 和支持 MCP 的客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 86 个 MCP 工具覆盖 blockout、贴图、绑定、动画到导出的流程
- 阶段间质量门：复杂度审计、z-fighting 自动修复、动画行程检测
- request_review 人工审核门与 MCP Copilot 面板实时显示命令日志
- 默认 glTF 导出可导入 Godot、Unity、Blender

## 适用场景

- 用 Claude Code 或 Cursor 生成 Minecraft Java/Bedrock/GeckoLib 模型
- 让 AI 逐像素绘制贴图并写关键帧动画
- AI 生成模型后通过截图和参考图比对自检

## 场景标签

 · 领域:AI 工具/3D 建模

## 证据(README 行号)

> L15: **Blockbench MCP** is an open-source Model Context Protocol server that connects AI assistants such as **Claude Cod
> L17: It has **86 MCP tools** over one local connection. They cover blockout, detailing, texturing, rigging, animation an
> L57: |**Bridge plugin** (`plugin/blockbench_mcp.js`)|Inside Blockbench (desktop)|Hosts a local HTTP endpoint on `127.0.0

## 星数曲线

```mermaid
xychart-beta
    title "sosadly/blockbench-mcp 星数(近 22 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 34 --> 109
    line [50, 51, 53, 40, 69, 73, 72, 73, 76, 78, 82, 85, 86, 89, 90, 92, 93, 97, 98, 100, 103, 103]
```

2026-10-29 50 → 2026-12-01 103（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b707669af257` · [字段定义](../../DATASET.md)*
