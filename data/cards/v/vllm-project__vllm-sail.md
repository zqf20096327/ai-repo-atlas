# vllm-project/vllm-sail

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/vllm-project/vllm-sail) · 组织维护 · 中文 README

**vLLM 的 T-Head 真武加速器硬件插件**

vLLM SAIL 是 vLLM 的硬件插件，将 vLLM 推理引擎连接到平头哥 SAIL 软件栈，为标准 vLLM Python API 与 OpenAI 兼容服务器提供 PPU 算子、注意力后端、量化和模型集成。要求真武 810E/M890 芯片、Linux、Python 3.10–3.13、SAIL SDK 及 hgcc/CMake/Ninja 构建工具链；vLLM 须以 VLLM_TARGET_DEVICE=empty 构建。通过 git clone 源码安装，无需真实设备即可运行部分测试。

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

- 将 PPU 内核、注意力后端、量化与模型集成接入 vLLM 标准 API 与 OpenAI 兼容服务器
- PPU FlashAttention 2/3、FlashMLA、线性注意力等多种注意力路径
- BF16/FP16、INT8、FP8、MXFP4 等量化路径与加载时在线量化
- 提供无需 PPU 设备即可运行的测试工具链

## 适用场景

- 在真武 AI 芯片上部署 vLLM 推理与在线服务
- 以 OpenAI 兼容接口提供本地模型服务
- 为 PPU 后端做内核验证与准确性测试

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L13: vLLM SAIL is a hardware plugin for vLLM.
> L16: vLLM Python API and OpenAI-compatible server.
> L56: |Hardware|Zhenwu 810E and Zhenwu M890 AI chips; build targets `ppu_10` and `ppu_15`|

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-sail 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 33 --> 53
    line [34, 36, 37, 38, 40, 41, 43, 44, 46, 48, 49, 50, 52, 52]
```

2026-12-02 34 → 2027-01-01 52（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `be144b77b755` · [字段定义](../../DATASET.md)*
