# youichi-uda/blender-mcp-pro

⭐ 34 · Python · 推送 2026-12-08 · [GitHub](https://github.com/youichi-uda/blender-mcp-pro) · [官网](https://blender-mcp-pro.abyo.net) · 个人维护

**让 AI 助手经 MCP 控制 Blender 的服务器与插件（127 工具）**

由 Blender 插件与 Python MCP 服务器组成的工具，将 Blender 的场景、材质、灯光、修改器、动画、几何节点等操作暴露为 127 个 MCP 工具，供 Claude Code、Claude Desktop、Cursor、Windsurf 等客户端以自然语言驱动 Blender。默认 stdio 传输，可选 Streamable HTTP 远程连接；采用懒加载（初始 15 个工具）并针对不支持的客户端提供 eager 模式。付费分发：itch.io 一次性 $15 或 Gumroad 订阅 $5/月（含 7 天试用，订阅版需 license key），插件部分 MIT。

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

- 127 个工具覆盖 17 类 Blender 操作（材质、几何节点、绑定、渲染、导入导出等）
- 支持 stdio 与 Streamable HTTP 两种 MCP 传输
- 懒加载机制：初始加载 15 个工具，按类别按需启用
- 集成 Poly Haven、Sketchfab 资产

## 适用场景

- 用自然语言让 Claude/Cursor 操作 Blender 建模、布光、渲染
- 批量多机位渲染与转台动画生成
- 通过对话设置 PBR 材质与三点布光工作流

## 场景标签

 · 领域:3D 创作/AI 工具集成

## 证据(README 行号)

> L3: Control Blender entirely from AI assistants (Claude Code, Claude Desktop, Cursor, Windsurf) via MCP.
> L5: **127 tools across 17 categories** — Scene management, materials, shader nodes, lights, modifiers, animation, geomet
> L141:     │ MCP Protocol (stdio)

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/blender-mcp-pro 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-19", "2026-12-09"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-10 33 → 2026-12-09 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e420e95bc892` · [字段定义](../../DATASET.md)*
