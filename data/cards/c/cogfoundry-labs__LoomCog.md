# cogfoundry-labs/LoomCog

⭐ 18 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/cogfoundry-labs/LoomCog) · 组织维护 · 中文 README

**AI workflow 编译器与运行时：把提示词/技能编译为可版本化流水线**

将提示词、技能与 agent workflow 编译为带版本的执行流水线：每个模型/工具调用成为带类型化输入、成本预算与质量检查的 ManagedCall 单元，先编译成显式执行图再运行，支持并行执行、逐行校验、失败行级重跑与中间结果复用。仓库采用 open-core：CLI、AI Work IR 规范与示例开源（Apache-2.0），编译与执行平台由 CogFoundry 托管。CLI 可与 Claude Code、Codex、Cline、OpenClaw 等 agent 配合，并集成 MCP 环境；复用产物分 LoomKit（生产线蓝图）与 SkillApp（可部署单元）两级。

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

- ManagedCall 机制：带类型输入/输出、成本预算与质量策略的受管模型调用
- 编译为显式执行图后再运行，支持并行、行级失败重跑与中间结果复用
- 开放的 AI Work IR 规范（Workflow IR 已有，Prompt IR 计划中）
- 两级复用：LoomKit 生产线蓝图与 SkillApp 可部署单元，经 API/MCP/CLI 调用

## 适用场景

- 批量生成需要逐条质检与失败重跑的内容生产流水线
- 跨模型路由以应对供应商 API 弃用与价格变化
- 把已编译的 workflow 打包为 SkillApp 供他人调用

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: AI workflow compiler and runtime.
> L121: LoomCog follows an open-core model: the CLI, the IR spec, and the examples are open source; compilation and the ex
> L191: The LoomCog CLI is the developer interface for defining, compiling, running, and managing AI workflows. It works a

## 星数曲线

```mermaid
xychart-beta
    title "cogfoundry-labs/LoomCog 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-23"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-16 18 → 2026-12-23 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d2a7e1d29e20` · [字段定义](../../DATASET.md)*
