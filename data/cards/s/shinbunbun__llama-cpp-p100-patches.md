# shinbunbun/llama-cpp-p100-patches

⭐ 71 · Nix · MIT · 推送 2026-12-07 · [GitHub](https://github.com/shinbunbun/llama-cpp-p100-patches) · 个人维护 · 中文 README

**面向 Tesla P100 的 39 个 llama.cpp 性能补丁集**

针对 llama.cpp（v1.1.0）的 39 个性能补丁，在 Tesla P100（GP100, sm_60）上开发并测量；仅 7 个限定于 Pascal 硬件，其余 31 个不限定硬件，覆盖 kernel 融合、调度器、top_k、shared memory 查找表等。补丁 32–47 针对长上下文稀疏注意力 MoE 工作负载，多数默认关闭、经环境变量启用。每个补丁附测量数据，README 给出与 stock 版本的吞吐对比及多次 rebase 的非回归验证，通过 nix flake 管理构建与检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 39 个补丁中 31 个不限定硬件范围（kernel 融合、调度器、采样路径等）
- 在 P100 上对 Qwen 系列模型测得 +76.8% 至 +137% 的 decode 吞吐变化（README 自述数据）
- 补丁 32–47 面向 262,144-token 上下文的稀疏注意力 MoE 场景，经环境变量默认关闭
- nix flake check 验证补丁零 fuzz 零 offset 应用

## 适用场景

- 在没有 DP4A 的 Pascal GPU 上运行 llama.cpp 量化推理
- 长上下文大 MoE 模型在 CPU offload 配置下的 prefill/decode 提速
- 复现或审查带逐补丁测量记录的 llama.cpp 性能改动

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: 39 performance patches for llama.cpp,
> L13: GP100 is the reason this exists. Alone among Pascal chips it has no DP4A and
> L55: End-to-end decode throughput from `llama-server`, geometric mean over three

## 星数曲线

```mermaid
xychart-beta
    title "shinbunbun/llama-cpp-p100-patches 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 59 --> 72
    line [60, 62, 63, 64, 66, 67, 68, 69, 68, 69, 70, 71, 71]
```

2026-11-08 60 → 2026-12-08 71（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `300ca44f8ca8` · [字段定义](../../DATASET.md)*
