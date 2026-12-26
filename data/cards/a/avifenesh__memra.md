# avifenesh/memra

⭐ 11 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/avifenesh/memra) · [官网](https://tiyuvta.ai) · 个人维护

**面向 NVIDIA Blackwell GPU 的 Rust+CUDA LLM 推理引擎**

用 Rust 与手写 CUDA 内核实现的 LLM 推理引擎，以单二进制 memra-server 提供 OpenAI 与 Anthropic 兼容 API，执行 NVFP4 与混合精度计算，请求路径中不含 Python。机制上按设备维护默认参数（投机解码 K 值等），每个模型和显卡设正确性门禁，tag 发布前须通过 kernel-check、run-gen、run-spec 三重验证并留存原始记录。预编译目标限定 compute capability 12.0/12.1 的 Blackwell 卡，其他架构需从源码构建或无构建目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制同时服务 OpenAI 与 Anthropic API，无 Python 依赖
- 手写 NVFP4 与混合精度 CUDA 内核，附按模型/显卡的正确性门禁
- 投机解码（MTP 头、DFlash2 drafter）、前缀缓存、工具调用、JSON-schema 输出
- 发布前 kernel-check/run-gen/run-spec 三重门禁并公布测量记录

## 适用场景

- 在 RTX PRO 6000 / RTX 50 系 / DGX Spark 上本地运行 GGUF 模型
- 通过 OpenAI 兼容 base_url 接入现有 SDK 应用
- 需要带逐条测量记录佐证性能数字的推理服务
- 在 24GB 显存内运行 9B-27B 级模型并控制解码速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **Memra is an LLM inference engine in Rust and CUDA for NVIDIA Blackwell: RTX PRO 6000, RTX
> L8: 50-series and DGX Spark.** One binary, `memra-server`, serves the OpenAI and Anthropic APIs from
> L51: Four steps from a Linux x86_64 host to a streamed reply, with no CUDA toolkit, `nvcc` or Python.

## 星数曲线

```mermaid
xychart-beta
    title "avifenesh/memra 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-22", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-10 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d8688994636c` · [字段定义](../../DATASET.md)*
