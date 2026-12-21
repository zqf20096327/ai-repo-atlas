# magiccodingman/MagicQuant

⭐ 49 · C# · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/magiccodingman/MagicQuant) · 个人维护

**为 llama.cpp 发现最优混合精度 GGUF 量化方案的 CLI 工具**

面向 llama.cpp 的基准驱动 GGUF 量化发现工具：读取已有量化配方中的张量精度分配，通过构建真实模型并测量 KLD 散度来评估各张量的压缩容忍度，搜索更优的混合精度组合。工作流为学习→测量→预测→验证→分享五步，支持张量冻结保护、克隆已发布配方到相关微调模型、组件独立评估，并导出模型卡与张量清单。以 .NET 全局工具分发，依赖本地 llama.cpp 工具链，Linux 为已验证平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于实测基准（KLD）发现混合精度 GGUF，而非沿用固定配方
- 支持张量冻结与保护载荷（如 NVFP4）后再优化其余张量
- 可将已发布配方克隆到兼容微调模型并本地基准测试
- 张量图复用精确编码，避免重复构建与评估

## 适用场景

- 为本地硬件寻找同体积下保真度更高的 GGUF 量化版本
- 把已发布的量化配方克隆到自己的微调模型上
- 在存储预算受限时对比多种量化方案后做出选择
- 发布模型时保护已优化的量化张量并压缩其余部分

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: MagicQuant is an open-source, benchmark-driven **mixed-precision GGUF discovery engine for llama.cpp**. Instead of 
> L37: MagicQuant is not another inference runtime or a guarantee that every model can be made smaller without a loss of c
> L94: dotnet tool install --global MagicQuant

## 星数曲线

```mermaid
xychart-beta
    title "magiccodingman/MagicQuant 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-11-22 49 → 2026-12-21 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `653f7d4a44f5` · [字段定义](../../DATASET.md)*
