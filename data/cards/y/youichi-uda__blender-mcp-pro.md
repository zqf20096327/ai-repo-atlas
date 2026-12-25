# youichi-uda/blender-mcp-pro

⭐ 35 · Python · 推送 2026-12-24 · [GitHub](https://github.com/youichi-uda/blender-mcp-pro) · [官网](https://blender-mcp-pro.abyo.net) · 个人维护

**通过 MCP 从 AI 助手控制 Blender 的付费服务器与插件**

由 Blender 插件与 Python MCP 服务器组成的付费工具包，提供 134 个工具、覆盖 17 类操作（场景、材质、着色器节点、灯光、修改器、动画、几何节点、渲染、导入导出、绑骨等）。AI 客户端经 stdio 或 Streamable HTTP 连接服务器，以自然语言驱动 Blender。要求 Blender 4.2 LTS+ 与 Python 3.10+；产品通过 Gumroad 订阅（$5/月，含 7 天试用）或 itch.io 一次性购买（$15）分发，Gumroad 渠道需配置许可密钥。支持懒加载，初始仅注册 18 个核心工具。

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

- 134 个工具覆盖 17 类 Blender 操作（材质/几何节点/绑骨/渲染等）
- 支持 Claude Code、Claude Desktop、Cursor、Windsurf、OpenAI Codex CLI 等客户端
- 懒加载：初始 18 个核心工具，按类别 enable_tools 激活
- 可选 MCP Pro Gate：execute_python 代码守卫、审计日志与 lean 模式

## 适用场景

- 用自然语言让 AI 助手搭场景、打灯、调材质并渲染
- 批量处理多机位渲染与转台动画
- 接入 Poly Haven / Sketchfab 资产并做绑骨诊断

## 场景标签

 · 领域:3D创作/AI工具集成

## 证据(README 行号)

> L3: Control Blender entirely from AI assistants (Claude Code, Claude Desktop, Cursor, Windsurf) via MCP.
> L5: **134 tools across 17 categories** — Scene management, materials, shader nodes, lights, modifiers, animation, geomet

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/blender-mcp-pro 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-25"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-26 34 → 2026-12-25 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7229103df71b` · [字段定义](../../DATASET.md)*
