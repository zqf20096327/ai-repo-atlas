# biubiutomato/TME-Agent

⭐ 39 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/biubiutomato/TME-Agent) · 个人维护

**为 LLM agent 提供结构化记忆的框架，支持规划回滚**

为 LLM agent 提供结构化记忆的框架，含 v1（树+图记忆、槽位任务跟踪）与 v2（空间记忆、回滚/替换、DAG 依赖、记忆感知问答）两个与论文对应的原型实现。核心组件包括任务记忆树（TMT）、指令分解器、任务关系推断模块 TRIM 与记忆感知 QA。通过 pip 安装 openai 依赖并配置 API key，用 run_case.py 运行 cases/ 目录下的 JSON 测试用例，示例在 ChatGPT-4o 上运行。README 声明处于活跃开发中，模块可能在最终发布前变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任务记忆树（TMT）层级结构化任务记忆
- 回滚/替换机制更新或撤销此前决策
- DAG 图推理表达子任务非线性依赖
- TRIM 模块分类任务关系（合并/依赖/回滚等）

## 适用场景

- 为多步骤 LLM agent 任务添加可回滚的记忆层
- 研究任务规划与子任务依赖建模
- 运行旅行预订/菜谱编辑/会议改期等示例用例

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Task Memory Engine (TME)** is a structured memory framework for LLM-based agents, enabling **multi-step task plann
> L7: This repository contains prototype code for two research versions of TME:

## 星数曲线

```mermaid
xychart-beta
    title "biubiutomato/TME-Agent 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-12-30 39 → 2027-01-02 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `8bb1b58db172` · [字段定义](../../DATASET.md)*
