# youichi-uda/blender-mcp-pro

⭐ 36 · Python · 推送 2026-12-24 · [GitHub](https://github.com/youichi-uda/blender-mcp-pro) · [官网](https://blender-mcp-pro.abyo.net) · 个人维护

**付费 MCP 服务器：让 AI 助手用自然语言控制 Blender**

由 Blender 插件与 Python MCP 服务器组成，通过 MCP 协议（默认 stdio，可选 Streamable HTTP）把 Claude Code、Claude Desktop、Cursor、Windsurf、OpenAI Codex CLI 等客户端接入 Blender。提供 134 个工具、17 个类别，覆盖场景、材质、着色器节点、灯光、修改器、动画、几何节点、相机、渲染、导入导出、UV、绑定等，并有 Poly Haven/Sketchfab 资产集成、懒加载（初始仅 18 个核心工具）、MCP Pro Gate 审计/精简模式。为付费产品：Gumroad 订阅 $5/月或 itch.io 一次性 $15。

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

- 134 个工具覆盖 17 个类别（材质、几何节点、绑定、渲染等）
- 支持 Claude Code/Desktop、Cursor、Windsurf、Codex CLI 等 MCP 客户端
- 懒加载机制：初始 18 个核心工具，按类别启用其余
- 可选 MCP Pro Gate：execute_python 代码检查、审计日志与精简模式

## 适用场景

- 用自然语言在 Blender 里创建材质、灯光、动画和渲染
- 批量处理多相机渲染与导出准备工作
- 给 AI 客户端接入 Blender 并对代码执行做审计限制

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Control Blender entirely from AI assistants (Claude Code, Claude Desktop, Cursor, Windsurf) via MCP.
> L5: **134 tools across 17 categories** — Scene management, materials, shader nodes, lights, modifiers, animation, geomet
> L7: ## Pricing

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/blender-mcp-pro 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-28", "2027-01-02"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-12-04 34 → 2027-01-02 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4f932f7a1d30` · [字段定义](../../DATASET.md)*
