# vllm-project/afd-plugin

⭐ 259 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/vllm-project/afd-plugin) · 组织维护

**面向 vLLM 的注意力-FFN 分离（AFD）外置插件**

afd-plugin 通过 vLLM 的通用插件入口点扩展 vLLM，提供插件自有的 worker 类、model runner、模型 wrapper、connector、配置校验、兼容 shim 以及面向 GPU 与 Ascend NPU 部署的硬件门控集成测试，无需修改 vLLM 源码树。使用方式为：安装对应硬件的 AFD、选择 connector 与受支持模型并按部署 recipe 操作、通过 --additional-config 传入角色与拓扑设置。README 注明项目仍处于实验阶段，需在不同硬件后端上做更大规模测试；模型、connector 与已测配置的支持范围需另行查阅支持矩阵。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 vLLM 通用插件入口扩展，不修改 vLLM 源码树
- 提供 worker 类、model runner、connector 与配置校验等组件
- 支持 GPU 与 Ascend NPU 部署，含硬件门控集成测试
- 提供 DeepSeek V4.1 Flash A5 八卡 NPU 示例 recipe

## 适用场景

- 在 vLLM 上部署 Attention 与 FFN 分离的推理架构
- 在 Ascend NPU 或 GPU 环境运行 AFD 配置
- 按官方 recipe 部署受支持的模型与 connector

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: external plugin for **Attention-FFN Disaggregation (AFD)**. It provides
> L17: The plugin extends vLLM through its general-plugin entry point without

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/afd-plugin 星数(近 8 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 248 --> 260
    line [249, 251, 252, 254, 256, 257, 258, 259]
```

2026-11-17 249 → 2026-12-16 259（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `578249e0ffdc` · [字段定义](../../DATASET.md)*
