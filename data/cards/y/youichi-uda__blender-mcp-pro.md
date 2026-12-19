# youichi-uda/blender-mcp-pro

⭐ 35 · Python · 推送 2026-12-16 · [GitHub](https://github.com/youichi-uda/blender-mcp-pro) · [官网](https://blender-mcp-pro.abyo.net) · 个人维护

**让 Claude/Cursor/Windsurf 经 MCP 自然语言操作 Blender 的付费服务器**

由 Blender 插件与 MCP 服务器组成，购买后以 ZIP 分发：插件在 Blender 内启动服务，MCP 服务器提供 17 类共 134 个工具，覆盖物体、材质、着色器节点、灯光、修改器、动画、几何节点、相机、渲染、导入导出、UV/贴图、批量处理、Poly Haven/Sketchfab 资产、绑骨与绑骨诊断等，由 MCP 客户端用自然语言调用。默认 stdio 传输，可选 Streamable HTTP；初始仅加载 18 个核心工具，按类别懒加载；附带 MCP Pro Gate 代码检查与审计日志模式。要求 Blender 4.2 LTS 以上、Python 3.10+，MCP Python SDK 须为 1.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 134 个工具分 17 类，覆盖建模到渲染导出全流程
- 18 个核心工具懒加载，按类别 enable_tools 激活
- MCP Pro Gate 可拦截 execute_python 危险代码并写审计日志
- 支持 Claude Code/Desktop、Cursor、Windsurf、Codex CLI 与 Streamable HTTP 传输

## 适用场景

- 用对话完成建模、材质、三点布光与相机设置
- 自然语言驱动关键帧动画与 Cycles 渲染出图
- 批量多相机渲染与转台渲染
- 为骨骼装配做健康检查与权重规范化

## 场景标签

 · 领域:3D 创作/AI 客户端集成

## 证据(README 行号)

> L3: Control Blender entirely from AI assistants (Claude Code, Claude Desktop, Cursor, Windsurf) via MCP.
> L5: **134 tools across 17 categories** — Scene management, materials, shader nodes, lights, modifiers, animation, geomet
> L25: - MCP-compatible client (Claude Code / Claude Desktop / Cursor / Windsurf / OpenAI Codex CLI)

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/blender-mcp-pro 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-18", "2026-12-19"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-20 34 → 2026-12-19 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `286b856645a4` · [字段定义](../../DATASET.md)*
