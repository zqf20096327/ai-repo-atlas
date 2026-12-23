# hybridgroup/yzma

⭐ 696 · Go · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/hybridgroup/yzma) · [官网](https://yzma.ai) · 组织维护

**在 Go 应用中直接集成 llama.cpp 做本地推理的库**

yzma 提供 Go 语言绑定，让开发者把 llama.cpp 库直接嵌入 Go 程序进行本地大模型与视觉语言模型推理，同进程调用、无外部服务器。通过 purego/ffi 避免 CGo，无需 C 编译器即可 go build。提供 CLI 下载预编译 llama.cpp 库与 GGUF 模型，附 SHA-256 校验，支持 CUDA/Metal/OpenVINO/Vulkan 等加速，并有 TinyGo + WebAssembly 的浏览器运行路径。维护 llama.cpp 版本兼容表。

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

- Go 直接调用 llama.cpp 同进程推理，无需外部模型服务器
- purego/ffi 实现，CGo 与 C 编译器均不需要
- 支持 CUDA、Metal、OpenVINO、Vulkan 硬件加速与自动检测
- TinyGo + WebAssembly 浏览器运行，含 WebGPU/CPU 多构建

## 适用场景

- 在 Go 服务中内置本地 LLM/VLM 推理
- 跨 Linux/macOS/Windows/树莓派/Jetson 部署本地推理应用
- 用 WebAssembly 在浏览器中离线运行模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: `yzma` lets you write Go applications that directly integrate `llama.cpp` for fully local inference using hardware a
> L12: - `yzma` uses the `purego` and `ffi` packages so CGo is not needed.
> L220: The idea is to make it easier for Go developers to use language models as part of "normal" applications without ha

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c9260e82af48` · [字段定义](../../DATASET.md)*
