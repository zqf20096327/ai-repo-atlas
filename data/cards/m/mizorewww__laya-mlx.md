# mizorewww/laya-mlx

⭐ 7,151 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/mizorewww/laya-mlx) · [官网](https://pypi.org/project/laya-mlx/) · 个人维护 · 中文 README

**在 Apple Silicon 上本地运行 Laya 类型化决策模型**

将 Convai Innovations 的 Laya 权重移植到 MLX 的独立运行时：通过一次双向前向传播，对受限问题（选项选择、量表评分、真伪判定）输出带校准概率的答案，不生成文本 token、无需 PyTorch/Transformers 或云端 API。提供语言路由、批量预测、置信度门控、大选项集（嵌入预筛/锦标赛）等能力，并附 CLI、HTTP 服务、MCP 服务器与 LangChain 等框架集成（extras 安装）。要求 Apple Silicon、macOS 14+ 与 Python 3.11+；不覆盖训练与微调。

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

- 单次前向传播输出校准概率，无 token 生成、无 JSON 解析
- 三个预转换 MLX 检查点（英文/多语言/typed-decisions），含校验与校验和
- CLI、HTTP 服务、MCP 服务器及 LangChain/LlamaIndex/CrewAI/Agno 集成
- 提供 Snake 演示与基准数据（M3 Max 上短决策约 7–13 ms）

## 适用场景

- 在 Mac 本地对候选选项做快速打分或真伪判定
- 为自动化流程（如游戏决策）提供低延迟本地判断
- 集成到 LangChain 等 agent 流程中作为结构化决策组件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Laya answers constrained questions (pick an option, score against a rubric, judge true or
> L10: Laya weights in MLX,
> L19: Requires Apple Silicon, macOS 14+ and Python 3.11+.

## 星数曲线

```mermaid
xychart-beta
    title "mizorewww/laya-mlx 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 7088 --> 7156
    line [7093, 7102, 7101, 7103, 7108, 7110, 7111, 7113, 7115, 7117, 7120, 7126, 7130, 7133, 7136, 7138, 7139, 7140, 7143, 7142, 7145, 7146, 7151, 7151]
```

2026-11-12 7,093 → 2026-12-11 7,151（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0eb6b9fad2c2` · [字段定义](../../DATASET.md)*
