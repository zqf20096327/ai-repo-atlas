# array2d/deepx

⭐ 53 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/array2d/deepx) · [官网](https://deepx.array2d.com/) · 个人维护 · 中文 README

**统一训练与推理的深度学习框架，用 KVLang 表达模型**

DeepX 是一个深度学习训练/推理框架，模型、训练与推理用 KVLang 语言表达，按 KVSpace/KVLang/DeepX 三层划分职责：路径寻址与资源生命周期、语法与读写码执行、张量数学含义与梯度优化。CPU 直接运行前向函数，CUDA 代码由 TileLang 从同一份函数生成（当前规则仅覆盖两层感知机）。感知机已支持静态反向自动微分训练；Llama、Qwen2/Qwen3 模型实现验证到前向与推理，训练一致性检查点尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- KVLang 统一表达模型、训练与推理，存储/执行/数学三层职责划分
- 同一份前向函数可在 CPU 直接运行或经 TileLang 生成 CUDA 读写码
- 读取 GGUF 与 Safetensors 建立张量索引
- 静态反向自动微分，求导只读函数定义

## 适用场景

- 在 CPU 上运行从感知机到 Qwen3-0.6B 的教程实验
- 读写自定义的模型层与梯度更新逻辑
- 用同一份函数定义生成 CUDA 推理代码

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: DeepX 用 KVLang 表达深度学习模型、训练与推理。读模型时，从 `forward.kv` 看到层之间的数据流，从 `loader.kv` 看到权重的类型和组织方式。普通函数（rwfunc）负责组合计算，读写码（rwkern
> L26: |2|KVLang|定义语法、读写权限、参数轴和执行栈。kvlanglayout 布局 KVLang 函数，rwkernellayout 登记读写码实现，v9 融合可证明等价的 CPU 计算，`rwkernelcuda` 委托 n

## 星数曲线

```mermaid
xychart-beta
    title "array2d/deepx 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-14", "2027-01-02"]
    y-axis "stars" 52 --> 55
    line [54, 53, 53]
```

2026-12-03 54 → 2027-01-02 53（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `01dfe4eda803` · [字段定义](../../DATASET.md)*
