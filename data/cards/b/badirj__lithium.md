# badirj/lithium

⭐ 7 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/badirj/lithium) · 个人维护

**在手机与小型设备固定内存预算内运行语言模型的推理引擎**

以 llama.cpp 内核为基础的本地推理运行时：测量设备硬件、规划并解释运行配置，把所有模型占用纳入统一内存账本，并对放不进 RAM 的 MoE 模型从存储流式读取专家（输出与全内存运行逐位一致）。提供 CLI 覆盖模型搜索/下载/校验、对话生成、基准测试、质量评测与本地 OpenAI 兼容服务器；另有 Rust、C ABI 及实验性 Kotlin/Dart/Swift 接口。当前状态 0.2 实验性，尚未在物理手机上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- MoE 专家流式读取：550 MiB 限制下运行 784 MiB 模型，输出逐位一致
- 统一内存账本，所有命令支持 --memory 上限
- lithium serve 提供本地 OpenAI 兼容服务器与实时内存演示页
- 内核来自 llama.cpp 未修改，附带与其他引擎的同条件对比基准

## 适用场景

- 在内存有限的笔记本/小型设备上运行 MoE 模型
- 以 OpenAI 兼容接口在本地服务一个 GGUF 模型
- 对本地模型做可复现基准与质量评测

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **More intelligence. Less hardware.** An open-source engine that runs language models on phones,
> L10: llama.cpp, unmodified. Lithium is the runtime around them:
> L43: |`lithium serve MODEL`|OpenAI-compatible server on localhost, with streaming, and a demo page with chat and live me

## 星数曲线

```mermaid
xychart-beta
    title "badirj/lithium 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-30 7 → 2027-01-02 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f0426824ad9d` · [字段定义](../../DATASET.md)*
