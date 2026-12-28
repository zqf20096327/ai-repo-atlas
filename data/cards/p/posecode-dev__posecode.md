# posecode-dev/posecode

⭐ 143 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/posecode-dev/posecode) · [官网](https://www.posecode.org/) · 个人维护

**面向动画工具、LLM 与网页产品的可检视 3D 人体动作文本格式**

Posecode 提供一种 .posecode 文本 DSL，将人体动作表示为带关节动作、角度、时长与约束的阶段文档，配套解析器、校验器与 Three.js/WebGL 客户端渲染器，并含正/逆运动学、地面锁定与活动范围约束检查。供开发者与动画工具使用；人类可直接编写，工具或 LLM 也可生成文档，但解析、校验与渲染本身不需要 AI 模型。仓库还提供浏览器 Playground、示例文件、MCP 服务器（暴露生成/校验/评审/分享工具）。许可按层划分：规范、解析器等为 Apache-2.0，渲染、嵌入、MCP 等为 AGPL-3.0，并提供商业许可路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .posecode DSL：关节动作、角度、时序与约束显式存储为可读文本
- 客户端解析与 Three.js/WebGL 渲染，同输入产出确定性结果
- MCP 服务器暴露生成、校验、评审与分享工具
- 活动范围（ROM）限制约束编写与 IK 生成的关节角度

## 适用场景

- 以可编辑文本编写并渲染健身/训练动作动画
- 在网页产品中嵌入可检视的 3D 动作展示
- 让 agent 通过 MCP 工具生成与校验动作文档

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L35: Posecode keeps those decisions in readable source. A human can write the document, an animation tool can emit it, o
> L131: - **Agent-friendly:** the MCP server exposes generation, validation, critique, and sharing tools.
> L171: 3. **Licensing restructure** — split the monorepo into an Apache-2.0 standard layer (spec, parser, share, language

## 星数曲线

```mermaid
xychart-beta
    title "posecode-dev/posecode 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 134 --> 144
    line [135, 136, 137, 138, 139, 141, 143, 143]
```

2026-11-29 135 → 2026-12-28 143（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d4ef1df8ea9b` · [字段定义](../../DATASET.md)*
