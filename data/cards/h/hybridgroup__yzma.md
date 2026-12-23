# hybridgroup/yzma

⭐ 696 · Go · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/hybridgroup/yzma) · [官网](https://yzma.ai) · 组织维护

**让 Go 应用直接集成 llama.cpp 做本地推理的库**

面向 Go 开发者的绑定库：通过 purego 和 ffi 直接调用 llama.cpp，无需 CGo 与 C 编译器，在同进程内调用库函数完成本地推理，无需外部模型服务器。支持 Linux/macOS/Windows 及 TinyGo+WebAssembly 浏览器运行，可用 CUDA、Metal、OpenVINO、Vulkan、ROCm 等硬件加速。自带 CLI 工具下载 GGUF 模型与 llama.cpp 预编译库（含 SHA-256 校验），并维护与 llama.cpp 各版本的兼容表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同进程函数调用 llama.cpp，无需外部模型服务器
- purego/ffi 实现绑定，无需 CGo 与 C 编译器
- CLI 下载预编译库与 GGUF 模型，含 SHA-256 校验与版本兼容表
- 支持浏览器内 WebAssembly 运行（CPU/WebGPU）

## 适用场景

- 在 Go 应用中嵌入本地 LLM/VLM 推理
- 跨平台分发无需容器或外部服务的本地推理程序
- 在浏览器中离线运行文本与图像模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: `yzma` lets you write Go applications that directly integrate `llama.cpp` for fully local inference using hardware a
> L228: The idea is to make it easier for Go developers to use language models as part of "normal" applications without ha

## 星数曲线

```mermaid
xychart-beta
    title "hybridgroup/yzma 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 677 --> 697
    line [678, 679, 681, 682, 683, 685, 683, 684, 685, 686, 688, 691, 692, 695, 694, 696, 696]
```

2026-11-24 678 → 2026-12-23 696（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f264625526ab` · [字段定义](../../DATASET.md)*
