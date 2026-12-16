# mizorewww/laya-mlx

⭐ 7,154 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/mizorewww/laya-mlx) · [官网](https://pypi.org/project/laya-mlx/) · 个人维护 · 中文 README

**Laya 类型化决策模型的原生 MLX 运行时，苹果芯片毫秒级决策**

Laya 模型的独立 MLX 移植版：用单次双向前向传播输出校准概率，回答受限问题（选项选择、评分量表、真伪判断），不生成 token、无需 PyTorch/Transformers 或云 API。要求 Apple Silicon、macOS 14+、Python 3.11+。提供 CLI、HTTP 服务、MCP 服务器，以及 LangChain/LlamaIndex/CrewAI/Agno 集成（extras 安装）。非 Convai Innovations 官方发布，CUDA/ONNX/训练不在范围内。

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

- 单次双向前向传播输出校准概率与置信度字段，无 token 生成
- M3 Max 上短决策中位延迟 13.4 ms（多语言检查点 7.4 ms）
- 语言路由、批量推理、置信度门槛、大选项集短名单/锦标赛机制
- 提供 CLI、HTTP、MCP 服务器及主流框架集成（extras 安装）

## 适用场景

- 在苹果芯片本地运行低延迟的分类/评分/判定决策
- 为 agent 工作流提供受限类型化决策而非文本生成
- 通过 CLI 或 HTTP 服务把决策能力嵌入工具与服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Laya answers constrained questions (pick an option, score against a rubric, judge true or
> L10: Laya weights in MLX,
> L67: - **Tools and services:** CLI (`laya-mlx predict`), HTTP (`laya-mlx-serve`), MCP (`laya-mlx-mcp-server`), evaluatio

## 星数曲线

```mermaid
xychart-beta
    title "mizorewww/laya-mlx 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 7104 --> 7159
    line [7108, 7110, 7111, 7113, 7115, 7117, 7120, 7126, 7130, 7133, 7136, 7138, 7139, 7140, 7143, 7142, 7145, 7146, 7151, 7153, 7155, 7153, 7151, 7151]
```

2026-11-17 7,108 → 2026-12-16 7,151（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ead54596e0f0` · [字段定义](../../DATASET.md)*
