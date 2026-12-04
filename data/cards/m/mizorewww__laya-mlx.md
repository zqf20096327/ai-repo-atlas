# mizorewww/laya-mlx

⭐ 7,140 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/mizorewww/laya-mlx) · [官网](https://pypi.org/project/laya-mlx/) · 个人维护 · 中文 README

**Apple Silicon 上本地运行 Laya 决策模型的 MLX 推理库**

将 Laya 开源权重移植到 MLX 的原生推理包：对约束性问题（选项挑选、量表打分、真伪判定）经一次双向前向传播输出校准概率，不生成 token、无 JSON 解析，不依赖 PyTorch/Transformers 或云端 API。提供 choice/score/noul 三类问题、语言路由、批处理与长文档、置信度门槛、大批量选项的预筛与锦标赛模式，并带 CLI、HTTP 服务、MCP 服务器及 LangChain/LlamaIndex/CrewAI/Agno 集成。要求 Apple Silicon、macOS 14+ 与 Python 3.11+。为独立移植，非 Convai Innovations 官方发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次双向前向传播输出校准概率，不生成 token
- choice/score/noul 三类约束性问题接口
- Router 语言路由、批量推理、置信度门槛与大批量选项预筛
- 提供 CLI、HTTP、MCP 服务器及多框架集成 extras

## 适用场景

- 在 Mac 本地以低延迟做选项决策与真伪判定
- 游戏/Agent 中每步调用约束决策（如 Snake 演示）
- 为工作流提供带置信度标注的评分与审查门槛

## 场景标签

 · 领域:机器学习/本地推理

## 证据(README 行号)

> L7: Laya answers constrained questions (pick an option, score against a rubric, judge true or
> L10: Laya weights in MLX,
> L19: Requires Apple Silicon, macOS 14+ and Python 3.11+.

## 星数曲线

```mermaid
xychart-beta
    title "mizorewww/laya-mlx 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 7007 --> 7152
    line [7050, 7055, 7019, 7076, 7088, 7092, 7093, 7102, 7101, 7103, 7108, 7110, 7111, 7113, 7115, 7117, 7120, 7126, 7130, 7133, 7136, 7138, 7139, 7140, 7140]
```

2026-11-01 7,050 → 2026-12-04 7,140（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5ceef598e0cf` · [字段定义](../../DATASET.md)*
