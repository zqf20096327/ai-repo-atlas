# posecode-dev/posecode

⭐ 143 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/posecode-dev/posecode) · [官网](https://www.posecode.org/) · 组织维护

**面向动画工具与 LLM 的 3D 人体动作文本 DSL 与渲染器**

提供 .posecode 文本语言、解析器、校验器与 Three.js/WebGL 渲染器，将关节动作、角度、时长与约束表达为可读文档并生成确定性 3D 人体动作。解析、校验与渲染不依赖 AI 模型；通过 MCP server 向 agent 暴露生成、校验、评审与分享工具，并附 LLM 编写指南、浏览器 playground 与 npm 包。仓库按 Apache-2.0（规范/解析器/LSP）与 AGPL-3.0（渲染/MCP/playground）分层，并提供商业许可路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- .posecode DSL 将关节、动作、角度、约束表达为可编辑文本
- MCP server 暴露生成、校验、评审与分享工具
- 解析与渲染在客户端完成，输出确定性结果
- ROM 限制约束编写与 IK 生成的角度范围

## 适用场景

- 以文本形式编写并校验 3D 人体动作动画
- 让 LLM 通过 MCP 工具起草与验证动作文档
- 在网页产品中嵌入可编程的 3D 动作渲染

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L16:  MCP Server
> L35: Posecode keeps those decisions in readable source. A human can write the document, an animation tool can emit it, o
> L131: - **Agent-friendly:** the MCP server exposes generation, validation, critique, and sharing tools.

## 星数曲线

```mermaid
xychart-beta
    title "posecode-dev/posecode 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 136 --> 144
    line [137, 138, 139, 141, 143, 143]
```

2026-12-04 137 → 2027-01-02 143（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1a82d177292f` · [字段定义](../../DATASET.md)*
