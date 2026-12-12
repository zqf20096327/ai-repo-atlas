# OrbisLoom/vertecs

⭐ 9 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/OrbisLoom/vertecs) · [官网](https://www.npmjs.com/package/@orbisloom/vertecs) · 组织维护

**面向 AI-agent 开发流程的 TypeScript 3D ECS 游戏引擎**

Vertecs 是一个 TypeScript 3D ECS 游戏引擎，核心为可无头运行的确定性模拟（core 子包零运行时依赖，可在 Node.js 中以数倍于实时的速度执行），配合基于 schema 校验的 CommandBus、JSON Schema 导出、声明式 EC/UI TSX、语义化 UI 树，以及基于 three 的 WebGL2/WebGPU 渲染层与 BatchedMesh 批处理。目标用户是游戏与模拟开发者，尤其需要 LLM 工具调用、MCP 集成、确定性回放与无 DOM 测试的场景。MIT 许可，经 npm 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无头 core 子包零运行时依赖，Node.js 下确定性模拟与回放
- Schema 校验 CommandBus 与 JSON Schema 导出，支持 LLM 工具调用与 MCP 集成
- 声明式 EC/UI TSX 与 collectUISemanticTree 语义 UI 树
- BatchedMesh 自动批处理与可选 WebGPU 渲染路径

## 适用场景

- 为游戏构建可被 AI agent 操作的无头模拟环境
- 在 Node.js 中运行自动化测试与确定性回放
- 用 TypeScript ECS + TSX 开发 Web 3D 游戏
- 通过语义 UI 树让 agent 理解与操作游戏界面

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: Vertecs — AI-Friendly TypeScript 3D ECS Game Engine
> L15: **Vertecs** (*Vertex + ECS*) is a standalone, **AI-friendly TypeScript 3D ECS game engine** built for deterministic
> L17: Its headless core (`@orbisloom/vertecs/core`) has **zero runtime dependencies** and runs cleanly in Node.js for hig

## 星数曲线

```mermaid
xychart-beta
    title "OrbisLoom/vertecs 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-10 9 → 2026-12-12 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5781a211aa0d` · [字段定义](../../DATASET.md)*
