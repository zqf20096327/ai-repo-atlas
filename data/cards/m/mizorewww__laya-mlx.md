# mizorewww/laya-mlx

⭐ 7,145 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/mizorewww/laya-mlx) · [官网](https://pypi.org/project/laya-mlx/) · 个人维护

**给 Apple Silicon 用户的本地类型化决策推理运行时，输出校准概率**

Laya 类型化决策模型的 MLX 原生移植与运行包：通过一次双向前向传播回答受约束问题（选项挑选、量规打分、真伪判断），返回带校准概率与置信度字段的结果，不生成 token、无需解析 JSON，不依赖 PyTorch/Transformers/云 API。提供 choice/score/noul 三种问题类型、语言路由、批量预测、置信度门控、大选项集短名单与锦标赛模式，附 CLI、HTTP 服务、MCP 服务及框架集成 extras。要求 Apple Silicon、macOS 14+、Python 3.11+；为独立移植，CUDA/ONNX/训练不在范围内。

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

- choice/score/noul 三类约束问题，单次前向返回校准概率
- M3 Max FP16 下短问题 13.4 ms 中位延迟，多语 checkpoint 7.4 ms
- 语言路由自动选 checkpoint，最多驻留两个
- CLI、HTTP、MCP 服务与 LangChain/LlamaIndex/CrewAI/Agno 集成（extras）

## 适用场景

- 本地低延迟地为 agent 流程做选项决策与打分
- 对游戏或控制循环做高频真伪/选项判断
- 离线环境下对文本命题输出带置信度的概率判断

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Laya answers constrained questions (pick an option, score against a rubric, judge true or
> L13: **13.4 ms** median for a short English decision, **7.4 ms** with the multilingual checkpoint (M3 Max, FP16).
> L19: Requires Apple Silicon, macOS 14+ and Python 3.11+.

## 星数曲线

```mermaid
xychart-beta
    title "mizorewww/laya-mlx 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 7007 --> 7157
    line [7019, 7076, 7088, 7092, 7093, 7102, 7101, 7103, 7108, 7110, 7111, 7113, 7115, 7117, 7120, 7126, 7130, 7133, 7136, 7138, 7139, 7140, 7143, 7142, 7145]
```

2026-11-07 7,019 → 2026-12-07 7,145（+126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6b90261f1d44` · [字段定义](../../DATASET.md)*
