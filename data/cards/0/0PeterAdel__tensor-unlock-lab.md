# 0PeterAdel/tensor-unlock-lab

⭐ 4 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/0PeterAdel/tensor-unlock-lab) · 个人维护

**面向 Linux RTX GPU 的优化与基准测试研究工具包**

以研究预览形式提供的 Linux 命令行工具，围绕 Zagitta/gpu-unlock 解锁机制展开独立验证：只读硬件诊断、设置/备份规划、opt-in 的 GEMM/精度/显存/BF16 训练基准包装器、FP8 累加精度校正实验与离线 stock vs unlocked 报告对比。安装仅需 git clone 与 Python 3.11+，诊断不写固件、不改驱动；自动解锁激活与系统回滚尚未实现。作者在参考机型 RTX 4060 Laptop 上报告了测量结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 只读诊断 tensorctl doctor，无需 root、不写固件、不上传数据
- 覆盖 FP8 E4M3/E5M2、INT4/INT8、FP16/BF16/TF32 精度与结构化稀疏基准
- 离线报告对比器支持多摘要与输出哈希审计
- 24 个哈希锚定的历史源与参考画像执行门控以支持复现

## 适用场景

- 对比 GPU 解锁前后同一工作负载的吞吐变化
- 对 FP8/BF16 训练与量化推理做数值正确性审计
- 以只读清单参与社区 GPU 兼容性报告

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L15: **+86.55% native FP8 dense · 205.23 effective FP8 sparse TFLOPS · +16.30% BF16 training**
> L26: Tensor Unlock Lab separates hardware acceleration, numerical correctness and application-level throughput. It docum
> L38: |Real AI|Measured BF16 training and quantized LLM inference; negative results included|

## 星数曲线

```mermaid
xychart-beta
    title "0PeterAdel/tensor-unlock-lab 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-09"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-30 3 → 2026-12-09 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `dedb756a4434` · [字段定义](../../DATASET.md)*
