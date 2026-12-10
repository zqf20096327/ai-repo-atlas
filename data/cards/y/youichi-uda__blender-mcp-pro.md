# youichi-uda/blender-mcp-pro

⭐ 34 · Python · 推送 2026-12-10 · [GitHub](https://github.com/youichi-uda/blender-mcp-pro) · [官网](https://blender-mcp-pro.abyo.net) · 个人维护

**让 Claude/Cursor 等 AI 助手通过 MCP 操控 Blender 的付费工具**

由 Blender 插件与 Python MCP 服务器组成的工具包，需在 itch.io 或 Gumroad 付费购买后下载 ZIP 安装。提供 129 个工具、覆盖 17 类 Blender 操作（场景、材质、着色器节点、灯光、修改器、动画、几何节点、渲染、导入导出、绑骨等）。默认 stdio 传输，可选 Streamable HTTP 远程连接；默认惰性加载 18 个核心工具；附带的 MCP Pro Gate 可对 execute_python 代码做静态检查、审计日志与 lean 模式，另含 12 个 Agent Skills。要求 Blender 4.0+ 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 129 个工具覆盖 17 类 Blender 操作
- 惰性加载：初始仅注册 18 个核心工具，按类别启用
- MCP Pro Gate：代码静态检查、审计日志与 lean 模式
- 附 12 个 Agent Skills（SKILL.md），含无需连接时的 bpy 配方

## 适用场景

- 用自然语言在 Blender 里建模、打光、做动画
- 远程通过 HTTP 连接控制 Blender 场景
- 限制 AI 生成代码的文件/网络访问并留下审计记录

## 场景标签

 · 领域:3D 制作/创意工具

## 证据(README 行号)

> L3: Control Blender entirely from AI assistants (Claude Code, Claude Desktop, Cursor, Windsurf) via MCP.
> L5: **129 tools across 17 categories** — Scene management, materials, shader nodes, lights, modifiers, animation, geomet
> L7: ## Pricing

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/blender-mcp-pro 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-19", "2026-12-10"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-11 33 → 2026-12-10 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `199b7fbeec66` · [字段定义](../../DATASET.md)*
