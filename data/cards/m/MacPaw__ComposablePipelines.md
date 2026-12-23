# MacPaw/ComposablePipelines

⭐ 32 · Swift · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/MacPaw/ComposablePipelines) · 组织维护

**Swift 开发者的 AI 管线组合 DSL、IR 与编译器包**

以 Swift package 形式提供的 AI 管线中间表示与编译器：声明式 DSL（result-builder 语法）降级为 Codable AST，编译器依据 @State 槽位的数据依赖推导执行图，walker 解释器以 epoch 增量重执行运行该图，模型与工具步骤通过 Executor 接口委托给用户提供的后端。自带 MockExecutor 与面向 OpenAI 兼容端点的 OpenAIChatExecutor，并附带 cp-demo 与 cp-agent 示例。运行需 Swift 6.1+ 工具链，支持 macOS 14+/iOS 17+/Linux。本仓库是 MacPaw 专有 AI 引擎 Elix 的开源镜像层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式 DSL 降级为 Codable AST，编译器自动推导执行图
- 基于 epoch 的增量重执行，跳过未变更的图前缀
- Executor 接口自定义运行时，walker 自身不运行模型
- 附带 AI coding agent 安装的 skill 安装脚本

## 适用场景

- 在 Swift/iOS 应用中用声明式 DSL 组合多步 AI 流程
- 构建工具调用型 agent（循环、分支作为管线原语）
- 将管线 AST 作为客户端与后端间的线上传输格式
- 接入任意 OpenAI 兼容端点运行 draft→revise→polish 等管线

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **An intermediate representation and compiler for AI pipelines in Swift.**
> L79: - **Bring your own runtime.** The walker never runs a model itself; it calls an `Executor` you
> L68: Composable Pipelines is the open authoring, IR, and compiler layer of **Elix**, MacPaw's

## 星数曲线

```mermaid
xychart-beta
    title "MacPaw/ComposablePipelines 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 28 --> 33
    line [29, 30, 32, 32]
```

2026-11-24 29 → 2026-12-23 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `87b09bc332f8` · [字段定义](../../DATASET.md)*
