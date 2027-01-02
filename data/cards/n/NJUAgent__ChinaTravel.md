# NJUAgent/ChinaTravel

⭐ 144 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/NJUAgent/ChinaTravel) · [官网](https://sh-jj.github.io/ChinaTravel/index.html) · 组织维护 · 中文 README

**面向语言代理的中国旅行规划真实场景基准评测**

ChinaTravel 是一个面向语言代理的旅行规划基准：结合结构化沙盒数据、自然语言查询、可执行 DSL 约束、常识校验与偏好评分，提供双语查询集与沙盒环境。评测器校验实体落地、时间顺序、交通有效性、用餐次数与硬约束，输出 schema、常识、硬约束、FPR 与偏好等指标。支持通过 OpenAI 兼容接口接入模型，提供 run/eval 入口脚本与回归测试；曾作为 IJCAI 2025/2026 与 AIC 2025 旅行规划挑战赛官方基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双语查询集与沙盒数据发布于 Hugging Face 与 ModelScope 镜像
- 评测器校验实体落地、时序、交通、用餐与硬约束多项指标
- agent_env 提供结构化 Python、CLI、HTTP、MCP 及工具调用接口
- 支持合成查询生成、翻译审计与固定沙盒导出工具链

## 适用场景

- 评测语言代理在复杂约束下的旅行规划能力
- 作为竞赛基准运行提交方案并对比得分
- 生成带可执行约束的合成查询用于代理研究

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: ChinaTravel is a real-world travel-planning benchmark for language agents. It
> L6: combines structured sandbox data, natural-language requests, executable DSL
> L7: constraints, commonsense validation, and preference-based scoring.

## 星数曲线

```mermaid
xychart-beta
    title "NJUAgent/ChinaTravel 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 141 --> 145
    line [142, 143, 144, 144]
```

2026-12-14 142 → 2027-01-02 144（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b7a06b9fbb5a` · [字段定义](../../DATASET.md)*
