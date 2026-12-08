# hybridgroup/yzma

⭐ 691 · Go · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/hybridgroup/yzma) · [官网](https://yzma.ai) · 组织维护

**Go 库：直接集成 llama.cpp 实现本地推理**

yzma 让 Go 开发者通过绑定 llama.cpp 在应用内实现完全本地的大模型与视觉语言模型推理，覆盖 Linux/macOS/Windows，并可通过 TinyGo 与 WebAssembly 在浏览器运行。采用 purego/ffi，无需 CGo 与 C 编译器；命令行工具按平台下载 llama.cpp 预编译库并校验 SHA-256，支持 CUDA/Metal/OpenVINO/Vulkan 等硬件加速。模型使用 GGUF 格式，附 VLM 多模态、交互聊天、WASM 等示例。需自行获取 llama.cpp 库文件并注意版本兼容表。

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

- 无需 CGo，purego/ffi 直接同进程调用 llama.cpp，无外部服务器
- 支持 CUDA、Metal、OpenVINO、Vulkan 硬件加速与跨平台编译
- TinyGo + WebAssembly 在浏览器运行文本与图像推理，模型不出本机
- 命令行工具下载 GGUF 模型与 llama.cpp 预编译库，SHA-256 校验

## 适用场景

- 在 Go 应用中直接嵌入本地 LLM/VLM 推理
- 在浏览器端实现无需服务器的本地模型聊天与图像问答
- 在 Raspberry Pi、Jetson 等设备上用 Go 做本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: `yzma` lets you write Go applications that directly integrate `llama.cpp` for fully local inference using hardware a
> L12: - `yzma` uses the `purego` and `ffi` packages so CGo is not needed.
> L48: The `yzma` command line tool downloads the `llama.cpp` prebuilt libraries for your platform. Your application can a

## 星数曲线

```mermaid
xychart-beta
    title "hybridgroup/yzma 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 671 --> 692
    line [672, 674, 675, 676, 677, 678, 679, 681, 682, 683, 685, 683, 684, 685, 686, 688, 691, 691]
```

2026-11-08 672 → 2026-12-08 691（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d5e3d89f0137` · [字段定义](../../DATASET.md)*
