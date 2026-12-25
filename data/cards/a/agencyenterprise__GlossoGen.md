# agencyenterprise/GlossoGen

⭐ 33 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/agencyenterprise/GlossoGen) · [官网](https://agencyenterprise.github.io/GlossoGen/) · 组织维护

**面向研究者的 LLM 多智能体受控实验平台**

一个运行 LLM 智能体团队受控实验的平台：场景将多个智能体置于带角色、通道与工具的模拟任务中，按轮次推进并记录每条消息、工具调用与模型响应，随后按选定指标打分。自带场景研究压力下的通信：智能体各自持有不完整信息，且每轮发送字符计入预算，促使其压缩与造词。需 Python 3.14，未发布至 PyPI，须通过 git 指定 release 标签安装；运行、评估与场景编写细节在文档中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体模拟按轮次推进并记录全部消息与工具调用
- 事件溯源的运行日志与 swap/fork 干预操作
- 按选定指标对运行进行事后评估打分
- 内置研究字符预算压力下通信演化的场景

## 适用场景

- 研究多智能体系统在信息不全条件下的协作行为
- 复现并干预多智能体实验（swap/fork）后对比指标
- 自定义场景与指标开展语言压缩/演化研究

## 场景标签

`多智能体` `模型评测` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L9: A platform for running controlled experiments on teams of LLM agents. A scenario
> L12: response, and scores the run with the metrics you pick. The scenarios shipped

## 星数曲线

```mermaid
xychart-beta
    title "agencyenterprise/GlossoGen 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 27 --> 34
    line [28, 30, 31, 32, 33, 33]
```

2026-11-26 28 → 2026-12-25 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `2c117e0a0f6c` · [字段定义](../../DATASET.md)*
