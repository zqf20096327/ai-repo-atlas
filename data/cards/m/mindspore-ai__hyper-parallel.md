# mindspore-ai/hyper-parallel

⭐ 221 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/mindspore-ai/hyper-parallel) · 组织维护 · 中文 README

**面向 Ascend SuperPoD 的分布式训练加速框架**

为华为 Ascend SuperPoD 集群提供分布式并行加速的训练框架：将并行、重计算、卸载等系统优化从模型代码解耦，通过声明式接口注入；支持集群级 SPMD/MPMD 与片上多核并行、CPU DRAM 与 NPU HBM 池化管理、拓扑感知调度、FP8 混合精度训练，并支持端到端确定性训练。兼容 Hugging Face 生态，直接读取 Transformers 配置与权重；以 torchrun 脚本或 Python API（fully_shard/init_device_mesh）使用，按月发布 beta、按季度发布稳定版，Apache 2.0 许可。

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

- 声明式注入并行/重计算/卸载，模型代码与系统优化解耦
- 直接读取 Hugging Face 配置与权重，复用 Transformers 实现
- 端到端确定性训练与比特级对齐校验，辅助复现与 SDC 检测
- CPU DRAM 与 NPU HBM 池化管理、拓扑感知调度、FP8 混合精度

## 适用场景

- 在 Ascend SuperPoD 上训练大语言与多模态模型
- 对 Hugging Face 模型做集群级并行改造而少改模型代码
- 需要训练结果可复现、排查静默数据损坏的场景
- 用 fully_shard 等 API 在 NPU DeviceMesh 上做数据并行分片

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L23: HyperParallel provides distributed parallel acceleration for Ascend SuperPoDs. Designed for resource pooling, peer-
> L29: - **Hugging Face ecosystem compatibility**: HyperParallel reads Hugging Face model configurations and pretrained we

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-parallel 星数(近 11 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-09"]
    y-axis "stars" 188 --> 224
    line [191, 204, 212, 214, 215, 216, 217, 216, 219, 221, 221]
```

2026-11-10 191 → 2026-12-09 221（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b045fe9bc8f4` · [字段定义](../../DATASET.md)*
