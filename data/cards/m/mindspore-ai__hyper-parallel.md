# mindspore-ai/hyper-parallel

⭐ 230 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/mindspore-ai/hyper-parallel) · 组织维护 · 中文 README

**面向 Ascend SuperPoD 的分布式并行训练加速框架**

HyperParallel 为华为昇腾 SuperPoD 提供分布式并行加速，覆盖集群级分布式并行与片上多核并行。核心机制包括：以声明式接口将并行、重计算、offload 与模型代码解耦；直接读取 Hugging Face 配置与权重并复用 Transformers 模型实现；支持计算、通信、数据预处理与随机数生成的端到端确定性（含比特对齐验证）；支持有约束的动态转静态混合执行。安装方式与源码构建选项由安装指南给出，单机八卡训练示例通过 torchrun 启动。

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

- 声明式接口注入并行、重计算与 offload，与模型代码解耦
- 兼容 Hugging Face 生态，直接读取配置与预训练权重
- 支持端到端确定性训练与比特对齐验证（检测 SDC）
- 支持 FP8 混合精度训练与 CPU DRAM/NPU HBM 池化管理

## 适用场景

- 在昇腾 SuperPoD 上训练 Qwen3、DeepSeek、Kimi 等大模型
- 需要对训练结果做确定性复现或检测静默数据损坏
- 以 fully_shard 等 API 对 PyTorch 模型做分布式改造

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L23: HyperParallel provides distributed parallel acceleration for Ascend SuperPoDs. Designed for resource pooling, peer-
> L27: - **Decoupling model code from system optimization**: HyperParallel separates parallelism, recomputation, and offlo

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-parallel 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-24"]
    y-axis "stars" 215 --> 232
    line [217, 216, 219, 221, 222, 224, 229, 231, 230]
```

2026-11-25 217 → 2026-12-24 230（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1754bbb2636e` · [字段定义](../../DATASET.md)*
