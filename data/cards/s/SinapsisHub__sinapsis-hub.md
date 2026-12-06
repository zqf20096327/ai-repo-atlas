# SinapsisHub/sinapsis-hub

⭐ 57 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/SinapsisHub/sinapsis-hub) · [官网](https://sinapsis.tech/) · 组织维护

**用统一契约组合模型、API 与代码构建 AI 系统的框架**

Sinapsis 提供以 Templates 与 Agents 为核心组件的 AI 系统构建框架：模型、框架、API、数据处理与自定义 Python 代码通过统一契约组合，各组件可保留各自的依赖栈与执行环境。以 monorepo 组织 100+ 独立发布的包，按需以 pip/uv 安装；Agent 定义与运行环境分离，支持本地、多进程与分布式执行。需要 Python 3.13+，同一步骤可通过 Python、CLI、VS Code、UI 与 API 使用。UI 尚未发布；商业化部分为 Sinapsis Cloud 托管平台。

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

- Templates/Agents 统一契约，组合不同依赖栈的组件而不强制同一 runtime
- 生态含 100+ 独立发布的包，按需安装所需能力
- 同一 Agent 模型可通过 Python、CLI、UI、VS Code 与 API 访问
- 计算与执行分离，支持并发、多进程、远程与分布式策略

## 适用场景

- 把 OCR、目标检测、LLM 调用等能力组合成一条处理管线
- 在不统一各组件依赖的前提下构建多模型 AI 应用
- 从本地原型扩展到分布式或多机执行
- 以 CLI 快速浏览与运行生态中的可用 Templates

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: Compose and build AI systems from reusable components. Combine models, frameworks, APIs, data, and custom code thro
> L185: Package capabilities as reusable **Templates**. Combine them into **Agents**, reuse them across applications, and 
> L231: Each package can have its own dependencies, optional features, version, and release lifecycle.

## 星数曲线

```mermaid
xychart-beta
    title "SinapsisHub/sinapsis-hub 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-12-04", "2026-12-06"]
    y-axis "stars" 41 --> 58
    line [42, 53, 54, 55, 56, 57, 57]
```

2026-11-18 42 → 2026-12-06 57（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `01d1a6b6e618` · [字段定义](../../DATASET.md)*
