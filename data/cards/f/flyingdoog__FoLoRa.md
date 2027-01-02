# flyingdoog/FoLoRa

⭐ 3 · C++ · MIT · 推送 2026-12-11 · [GitHub](https://github.com/flyingdoog/FoLoRa) · [官网](https://arxiv.org/abs/2610.24816) · 组织维护

**在手机 NPU 上做 LoRA 训练的研究代码**

基于 llama.cpp 分叉 Tandem 的训练运行时：将冻结权重的前向、激活重算与输入梯度放在骁龙 Hexagon NPU 上执行，CPU 保留训练图、LoRA 适配器与优化器，面向夜间个性化微调场景（白天收集的标注夜间成为一次 LoRA 更新）。需 x86_64 Linux 主机配合 Android NDK 与 Hexagon SDK 交叉编译，部署到指定骁龙机型的手机上训练，README 附 arXiv 论文与复现基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NPU 执行冻结权重三个乘积，CPU 管理训练图、适配器与优化器
- 支持中断后逐位一致地恢复训练，每步保存检查点
- 支持 Qwen3.5/Qwen3/Llama-3.2 系列 0.8B–4B 模型的 LoRA 训练
- 夜间整跑需夹扇散热，无风扇约 18 分钟触发温控

## 适用场景

- 在骁龙旗舰手机上对本地 LLM 做夜间个性化 LoRA 微调
- 复现论文中 NPU 与 GPU 训练精度的对比实验
- 研究移动端 NPU 训练运行时的实现方式

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L7: FoLoRa trains LoRA adapters for LLMs with ordinary backpropagation on a phone, using the Hexagon NPU of Snapdragon
> L63: **Requirements.** A phone with a Snapdragon 8 Elite (Hexagon v79) or Snapdragon 8 Elite Gen 5 (Hexagon v81) and 16 

## 星数曲线

```mermaid
xychart-beta
    title "flyingdoog/FoLoRa 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a2f0ca116ae6` · [字段定义](../../DATASET.md)*
