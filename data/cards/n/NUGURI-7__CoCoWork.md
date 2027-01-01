# NUGURI-7/CoCoWork

⭐ 17 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/NUGURI-7/CoCoWork) · [官网](https://cocowork.nuguri.org) · 个人维护 · 中文 README

**企业内部 AI 业务能力门户：汇集业务 Agent 并支持多 Agent 协作**

面向企业员工的门户，将不同部门和业务线的业务 Agent 与 AI 工作流集中到同一入口，各能力保留自身业务规则。核心机制包括 supervisor 拆解分派任务、成员执行回报并汇总的多 Agent 协作，@ 直连指定成员，Skill 在一次性 Docker 容器沙箱执行并将产出物落对象存储，以及把每个知识库封装为 retriever tool 由模型自行决定检索时机的 Agentic RAG。部署依赖 Python/uv、Node.js、PostgreSQL（pgvector）、Redis，沙箱需 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- supervisor 拆解任务、成员独立执行、fallback 不中断整轮回复的多 Agent 协作
- 知识库封装为 retriever tool，检索时机与跨库检索由模型推理决定
- 向量/全文/混合三种检索模式，可经 rerank 模型精排
- Skill 沙箱在一次性 Docker 容器执行，产出物落对象存储并可跨对话复用

## 适用场景

- 企业员工按部门使用各自的业务 Agent 完成办公材料制作
- 多个 Agent 围绕同一任务分工协作（如资料查询与文档制作）
- 按既定规则对合同做初审并输出问题明细供人工复核
- 在门户中挂载企业知识库进行 Agentic RAG 问答

## 场景标签

`多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7: CoCoWork 面向企业员工，目标是把为不同部门和业务线开发的 **业务 Agent 与 AI 工作流**汇集到同一个门户。各项能力保留自己的业务规则。员工可以直接使用一项业务能力，也可以让多个 Agent 围绕同一项任务分工协作
> L34: supervisor 接收指令后拆解任务并分派至成员，成员独立执行并回报结果，由 supervisor 汇总。执行过程完整可见：工具调用、中间产出与失败重试实时展开于对话流。
> L54: 知识库不以「检索结果拼进 system prompt」的方式接入，而是**每个知识库封装为一个独立工具**（retriever tool）交给模型：检索时机、检索内容、是否需要多次检索、跨哪几个库检索，均由模型在推理过程中自行决定

## 星数曲线

```mermaid
xychart-beta
    title "NUGURI-7/CoCoWork 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-25", "2026-12-28", "2027-01-01"]
    y-axis "stars" 14 --> 18
    line [16, 15, 16, 17, 17]
```

2026-12-03 16 → 2027-01-01 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b5471ee65887` · [字段定义](../../DATASET.md)*
