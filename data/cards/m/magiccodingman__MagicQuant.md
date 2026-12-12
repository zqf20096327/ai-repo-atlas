# magiccodingman/MagicQuant

⭐ 49 · C# · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/magiccodingman/MagicQuant) · 个人维护

**为 llama.cpp 搜索最优混合精度 GGUF 量化方案的 .NET 工具**

MagicQuant 是面向 llama.cpp 的混合精度 GGUF 发现引擎：读取现有量化配方中的张量精度分配，测量候选组合的实际文件体积与保真度（KLD），预测并验证有价值的组合，导出 GGUF 模型、测量数据与可复用张量配方。支持将已发布配方克隆到兼容微调权重、冻结受保护张量、配置压缩锚点等工作流。需 .NET 10 SDK，Linux 为经测试平台，Windows 未验证完整流程。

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

- 基于实测 KLD 与文件体积的混合精度发现流水线（学习→测量→预测→验证→导出）
- 将已发布张量配方克隆到兼容源权重并本地基准测试
- 支持精确张量冻结与 NVFP4/MXFP4 等受保护载荷保留
- 导出 model card、测量结果与张量清单供复用

## 适用场景

- 在给定存储预算下为本地硬件挑选量化模型
- 将公开量化方案迁移到自己的微调模型
- 在压缩时保留已优化的张量表示

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: MagicQuant is an open-source, benchmark-driven **mixed-precision GGUF discovery engine for llama.cpp**. Instead of 
> L88: Linux is the tested campaign platform. Windows has automated build, regression and packaged CLI checks; full Window
> L93: dotnet tool install --global MagicQuant

## 星数曲线

```mermaid
xychart-beta
    title "magiccodingman/MagicQuant 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-11-13 49 → 2026-12-12 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e90485d47bac` · [字段定义](../../DATASET.md)*
