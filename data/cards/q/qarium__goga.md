# qarium/goga

⭐ 46 · Python · BSD-3-Clause · 推送 2026-12-15 · [GitHub](https://github.com/qarium/goga) · 个人维护

**AI-SDLC 工程平台：把开发流程编排为可复用的 agent 管线**

Goga 将软件工程流程声明为可复用的管线（pipeline），把能力封装为工具包（goga-tool-*），并在各阶段调用任意已安装的 CLI agent（Claude、Codex、OpenCode、Cursor、Qwen 等）。内置规格驱动开发（SDD）参考周期，管线为扁平 YAML，支持 communication 检查点切换自主/人工介入执行、workflow 按阶段配置 agent 与环境、循环重试、自动审批等。运行时通过 Docker 容器执行，运行状态持久化以支持中断恢复。安装用 pipx，需宿主机可访问 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 管线以扁平 YAML 声明阶段，与具体 agent 解耦，可按阶段更换执行 agent
- 内置 6 条管线：development、refinement、bugfix、patch、review、sync
- workflow 提供 16 个配置项：按阶段 agent、loop 重复、auto 审批、manual 暂停、env 注入等
- goga drift 对照声明与代码，以退出码报告差异

## 适用场景

- 用统一流程让不同 CLI agent 执行从规格到验收的完整开发周期
- 在管线中按阶段混用不同 agent（如 codex 编写、claude 评审）
- 对既有代码库做规格与实现的一致性检查

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: Goga turns engineering processes into reusable software. Define them as pipelines, package capabilities as tools, us
> L16:  A declarative scenario of stages an agent walks through to deliver work, with <code>communication</code> checkpoin
> L24: AI development without a framework collapses into uncoordinated agent runs — the cycle cannot be reproduced, there 

## 星数曲线

```mermaid
xychart-beta
    title "qarium/goga 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-20"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 46]
```

2026-11-21 44 → 2026-12-20 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e1815f431857` · [字段定义](../../DATASET.md)*
