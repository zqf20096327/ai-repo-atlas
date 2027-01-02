# oktin-labs/oktin

⭐ 141 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/oktin-labs/oktin) · [官网](https://oktin-labs.github.io/) · 组织维护

**给开发者的纯 Rust 无头 LLM 推理引擎，直读 SafeTensors**

用 Rust 编写的无头 LLM 推理引擎，内存映射直接加载 Hugging Face SafeTensors 检查点，无需 GGUF 转换、Python 或 Docker；CPU SIMD 与 CUDA/ROCm/Vulkan/Metal 后端运行推理。提供 CLI（含 JSON 流式输出）、Rust SDK、8 符号 C-ABI，以及兼容 OpenAI/Anthropic 路由的本地网关 oktin-edge。默认零数据留存模式（RAM-only、本地 socket、无日志）。通过 curl 脚本或 PowerShell 安装预编译二进制，亦支持源码编译；license 字段存在但具体条款未在 README 展示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接内存映射 Hugging Face SafeTensors，零格式转换
- CLI、Rust SDK、C-ABI 与 OpenAI/Anthropic 兼容网关四种接入面
- CPU/CUDA/ROCm/Vulkan/Metal 五类后端，附硬件实测基准表
- 默认严格零数据留存（RAM-only、0600 socket、无日志）

## 适用场景

- 在本地或边缘设备上直接加载 HF 检查点运行 LLM 推理
- 通过本地网关为应用提供 OpenAI/Anthropic 格式 API
- 以 C-ABI 或 Rust SDK 将推理嵌入自有程序
- 离线或隐私敏感环境下的私有部署推理

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: Oktin — Headless LLM Inference Engine in Rust with Native GPU Kernels
> L23: - **Embeddable everywhere:** CLI (`--json`, `--json-stream`), Rust SDK (`oktin-engine`), 8-symbol C-ABI (`oktin-ffi
> L115: ||Oktin|`llama.cpp`|`vLLM` / `SGLang`|`TensorRT-LLM`|

## 星数曲线

```mermaid
xychart-beta
    title "oktin-labs/oktin 星数(近 9 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 147
    line [3, 4, 18, 63, 89, 109, 113, 134, 134]
```

2026-12-23 3 → 2027-01-02 134（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `01b785c5d70c` · [字段定义](../../DATASET.md)*
