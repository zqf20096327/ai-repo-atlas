# vllm-project/afd-plugin

⭐ 250 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/vllm-project/afd-plugin) · 组织维护

**为 vLLM 提供 Attention-FFN 分离部署的外部插件**

afd-plugin 是 vLLM 生态的外部插件，实现 Attention-FFN 分离（AFD）架构：提供插件自有的 worker 类、model runner、model wrapper、connector、配置校验、兼容性 shim，以及面向 GPU 与 Ascend NPU 的硬件门控集成测试。通过 vLLM 通用插件入口扩展，不修改 vLLM 源码树。使用方式为安装 AFD、选择 connector 与受支持模型后按部署配方配置，经 --additional-config 传入角色/拓扑设置。README 注明项目仍处于实验阶段，需在更多硬件后端上做大规模测试。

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
- 提供 worker 类、model runner、connector、配置校验与兼容 shim
- 支持 GPU 与 Ascend NPU 部署的硬件门控集成测试
- 提供模型/connector 支持矩阵与部署配方（含 8 卡 NPU 模板）

## 适用场景

- 在 vLLM 上部署 Attention 与 FFN 分离的推理架构
- 在 Ascend NPU 上按 E2E 命令部署分离式服务
- 为分离部署选择 connector 与受支持模型并查阅支持矩阵

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **afd-plugin** is a vLLM
> L17: The plugin extends vLLM through its general-plugin entry point without
> L11: tests for GPU and Ascend NPU deployments.

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/afd-plugin 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2027-01-02"]
    y-axis "stars" 246 --> 260
    line [256, 257, 258, 259, 247, 248, 248]
```

2026-12-03 256 → 2027-01-02 248（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `dee3aa40de83` · [字段定义](../../DATASET.md)*
