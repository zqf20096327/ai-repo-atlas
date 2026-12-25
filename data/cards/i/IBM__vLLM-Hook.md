# IBM/vLLM-Hook

⭐ 187 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/IBM/vLLM-Hook) · [官网](https://arxiv.org/abs/2603.06588) · 组织维护

**vLLM 插件库：让开发者检查与操控模型内部状态**

MIA（vLLM-Hook）是 IBM Research 发起的 vLLM 插件库，提供对运行于 vLLM 推理引擎的大模型的内部状态检查、分析与操控能力，包括注意力模式/注意力头/隐藏态捕获与激活转向干预，无需改写模型文件。支持离线（MiaLLM）与服务器（vllm serve + MiaClient）两种运行方式，默认在 CUDA graphs 下运行；要求 vLLM 0.32 的 V2 model runner、Linux、NVIDIA GPU（CUDA 13 驱动，在 H100 80GB 上验证）。提供注意力追踪安全护栏、重排序、幻觉检测等示例应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型无关的 vLLM 插件系统，不重写模型文件
- 支持内部状态捕获（hidden states、Q/K、attention）与激活转向
- 默认保留引擎 CUDA graphs，捕获/转向开销为解码吞吐的百分之几
- 支持张量并行（部分用例）与 rpc/disk 两种存储方式

## 适用场景

- 在 vLLM 服务运行时捕获与分析注意力/隐藏态
- 通过激活转向增强指令遵循
- 构建模型内安全护栏与幻觉检测
- 调试开放权重模型的内部行为

## 场景标签

 · 领域:LLM 基础设施/模型内部检查与操控

## 证据(README 行号)

> L10: MIA is a plugin library designed to let developers and researchers **inspect**, **analyze**, and **steer** the inte
> L118: MIA registers itself as a vLLM plugin, so every vLLM engine in this environment loads it: without
> L290: vLLM-Hook MIA was started by IBM Research.

## 星数曲线

```mermaid
xychart-beta
    title "IBM/vLLM-Hook 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25"]
    y-axis "stars" 171 --> 188
    line [172, 173, 175, 176, 179, 180, 182, 185, 187, 187]
```

2026-11-26 172 → 2026-12-25 187（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `80834ec99b9f` · [字段定义](../../DATASET.md)*
