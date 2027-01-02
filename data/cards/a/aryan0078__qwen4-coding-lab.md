# aryan0078/qwen4-coding-lab

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/aryan0078/qwen4-coding-lab) · [官网](https://aryan0078.github.io/qwen4-coding-lab/) · 个人维护

**Qwen4 编码能力实验框架：在消费级硬件上做验证式修复与评测**

围绕 Qwen4-35B-A3B-Unbound 的开放研究仓库，目标是让模型在消费级硬件上更可靠地解不熟悉的编码任务，并以固定预算对比 Claude Opus 5.5。提供 core-v2 公开评测套件（18 个生成 Python 函数、189 个用例）、HumanEval+ 附加套件、配对报告提交协议与数据隔离机制（训练/开发/终评分离）。工具仅用 Python 标准库，克隆仓库即可运行基线检查与投影适配器校验，GPU 步骤为可选。独立于 Qwen 与 Anthropic 的社区项目。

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

- core-v2 公开评测套件：18 个任务、189 个测试用例，含 Markdown fence 提取判分
- 数据隔离协议：离线 custodian 校验来源与近重复，冻结数据池
- 无需 GPU 的元数据检查路径，标准库实现，附 Colab notebook
- 社区贡献分档：按笔记本/消费 GPU/多卡/集群提供任务清单

## 适用场景

- 在消费级 GPU 上复现并提交配对的编码基准运行
- 对本地 OpenAI 兼容端点做代码阅读探针冒烟测试
- 研究失败编辑学习与 n-gram 记忆读取器适配的效果

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L11: **Make Qwen4-35B-A3B-Unbound solve unfamiliar coding tasks more reliably on consumer hardware, then measure how clo
> L39: The public **core-v2** suite checks 18 generated Python functions against 189 cases. It is a small development suit
> L102: Compare one submitted solution per task using fixed tools, context, token and time limits. Score each track separa

## 星数曲线

```mermaid
xychart-beta
    title "aryan0078/qwen4-coding-lab 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 6, 7, 8, 8]
```

2026-12-23 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ac611999b112` · [字段定义](../../DATASET.md)*
