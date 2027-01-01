# hybridgroup/yzma

⭐ 700 · Go · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/hybridgroup/yzma) · [官网](https://yzma.ai) · 组织维护

**让 Go 开发者在应用中直接集成 llama.cpp 做本地推理**

yzma 是一个 Go 语言库，通过 purego 与 ffi 包绑定 llama.cpp 库，无需 CGo 与 C 编译器即可在同一进程内调用本地大模型推理。支持文本与视觉语言模型（VLM）、聊天、采样器链、嵌入等能力，可在 Linux/macOS/Windows 及浏览器（TinyGo + WebAssembly，CPU 或 WebGPU）运行。命令行工具负责下载与校验 llama.cpp 预编译库（SHA-256），并自动检测 CUDA/ROCm；版本兼容表明确了 llama.cpp 与 yzma 的对应关系。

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

- 通过 purego/ffi 绑定 llama.cpp，无需 CGo 与 C 编译器
- 同进程函数调用，无需外部模型服务器
- 支持 CUDA、Metal、OpenVINO、Vulkan 等硬件加速
- 支持浏览器端 WebAssembly 运行（WebGPU/CPU），模型不出用户机器

## 适用场景

- 在 Go 应用中直接嵌入本地 LLM/VLM 推理
- 浏览器端本地运行文本与图像模型
- 跨平台（含树莓派、Jetson）部署本地推理程序

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: `yzma` lets you write Go applications that directly integrate `llama.cpp` for fully local inference using hardware a
> L12: - `yzma` uses the `purego` and `ffi` packages so CGo is not needed.
> L234: `yzma` is now ready to be used to build complete applications that incorporate language models directly into your 

## 星数曲线

```mermaid
xychart-beta
    title "hybridgroup/yzma 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 683 --> 701
    line [684, 685, 686, 688, 691, 692, 695, 694, 696, 697, 698, 700, 700]
```

2026-12-03 684 → 2027-01-01 700（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `99d29b6fc310` · [字段定义](../../DATASET.md)*
