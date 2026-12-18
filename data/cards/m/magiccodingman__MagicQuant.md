# magiccodingman/MagicQuant

⭐ 49 · C# · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/magiccodingman/MagicQuant) · 个人维护

**为 llama.cpp 搜索最优混合精度 GGUF 量化组合的工具**

面向 llama.cpp 工具链的量化发现引擎：读取模型内部张量精度分配，通过构建真实 GGUF 并做基准测量，寻找大小与保真度之间更优的组合，输出精选 GGUF、测量数据与可复用的张量配方。工作流为学习→测量→预测→验证→分享五步，支持把已发布配方克隆到相关微调模型、冻结指定张量格式（如 NVFP4/MXFP4）。以 .NET 全局工具分发，Linux 为已测试平台，Windows 未验证完整流程。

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

- 混合精度 GGUF 发现：学习现有配方并实测张量级压缩容忍度
- 配方克隆：把已发布张量配方克隆到兼容微调权重并本地基准测试
- 张量冻结与精确映射（支持 NVFP4/MXFP4 保护性载荷）
- 导出模型卡、测量结果与张量清单（manifest）供复用

## 适用场景

- 为本地硬件寻找存储预算内保真度更高的 GGUF 版本
- 把已发布的量化配方迁移到自己的微调模型上
- 保护已优化的张量表示，仅对其余张量做压缩探索

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: MagicQuant is an open-source, benchmark-driven **mixed-precision GGUF discovery engine for llama.cpp**. Instead of 
> L37: MagicQuant is not another inference runtime or a guarantee that every model can be made smaller without a loss of c
> L89: Linux is the tested campaign platform. Windows has automated build, regression and packaged CLI checks; full Window

## 星数曲线

```mermaid
xychart-beta
    title "magiccodingman/MagicQuant 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-11-19 49 → 2026-12-18 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4e935aade86d` · [字段定义](../../DATASET.md)*
