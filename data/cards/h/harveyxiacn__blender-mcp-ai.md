# harveyxiacn/blender-mcp-ai

⭐ 22 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/harveyxiacn/blender-mcp-ai) · 个人维护 · 中文 README

**让 AI 助手通过 MCP 协议控制 Blender 的服务器**

开源 MCP 服务器加 Blender 插件的双组件项目：FastMCP 服务器通过 stdio 或 HTTP 接收 AI 客户端指令，Blender 插件经本地 TCP 执行 Python API 操作。提供 388 个工具覆盖建模、材质、动画、渲染、绑定；默认 skill 配置仅加载 46 个工具，12 个技能组按需激活以精简模型上下文；带视口/渲染截图的多模态审查回路、检查点系统、确定性本地自然语言建模解析器。兼容 Blender 4.x/5.x，尚未发布 PyPI，需克隆仓库源码安装。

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

- 388 个 MCP 工具、58 个模块，覆盖建模/材质/动画/渲染/绑定
- 6 种工具配置方案与按需技能加载，控制 AI 上下文占用
- 视口与渲染截图反馈，支持多模态 AI 自审迭代
- 自然语言建模解析器本地确定性运行，返回可编辑 JSON 计划

## 适用场景

- 用自然语言描述场景让 AI 在 Blender 中建模
- 让 AI 生成并增强美术提示词再转成建模任务书
- 高风险操作前建立检查点并可还原

## 场景标签

 · 领域:3D 制作/AI 工具集成

## 证据(README 行号)

> L42: - **MCP Server** (`src/blender_mcp/`) — a FastMCP server exposing Blender operations as MCP tools
> L39: **Blender MCP AI** is an open-source Model Context Protocol server that lets AI assistants control Blender through 

## 星数曲线

```mermaid
xychart-beta
    title "harveyxiacn/blender-mcp-ai 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-04", "2026-12-22"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-23 20 → 2026-12-22 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `c2a38f0bea52` · [字段定义](../../DATASET.md)*
