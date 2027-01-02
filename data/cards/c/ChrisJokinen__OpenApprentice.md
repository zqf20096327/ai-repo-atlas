# ChrisJokinen/OpenApprentice

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ChrisJokinen/OpenApprentice) · 个人维护

**面向编程学习者的 AI 学徒制框架：自适应课程与能力评估**

以 CLI 形式提供的开源编程学徒制框架，用于发现语言知识、生成可本地审阅的自适应课程提案、通过实践作业教学、基于证据模型评估能力并跟踪长期学习进度。当前仅支持 Go 语言，知识模型覆盖刻意受限。内置 provider 无关的 agent 运行时，含顺序工作流、移交控制与审批 API，调用 provider 前会展示并发送确认请求；仅提供通用演示 agent 和两个教育 agent（导师与测试评估器）。隐私设计为本地化，禁止向仓库提交学生数据。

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

- 版本感知的知识模型与 Go 语言发现管道（含证据契约）
- 本地可审阅的课程提案格式与能力证据模型
- provider 无关的 agent 运行时，执行前展示并确认请求
- 本地化的反馈、同意控制与隐私规范

## 适用场景

- 按自适应课程学习 Go 编程并跟踪进度
- 通过作业导师与测试评估 agent 获得教学辅助
- 本地管理学习档案与能力评估记录

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: An open-source, AI-driven programming apprenticeship framework that discovers
> L66: ## AI provider adapters
> L75: The provider-independent agent runtime, local execution records, sequential

## 星数曲线

```mermaid
xychart-beta
    title "ChrisJokinen/OpenApprentice 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3ecf3a7d86e9` · [字段定义](../../DATASET.md)*
