# fdkevin0/XeDeek

⭐ 9 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/fdkevin0/XeDeek) · 个人维护

**面向 Intel Arc A770 与 CPU MoE 的 Rust LLM 推理引擎**

以 Safe Rust 编写的 LLM 推理引擎，通过 Intel Level Zero ESIMD 实现 GPU 内核，不依赖 SYCL，支持 CPU AVX-512/AVX2 MoE 异构推理。直接从 HF 读取 Safetensors 权重（AutoRound、MXFP4、GPTQ、FP8/BF16 等格式），无 libsycl 与 Python 运行时依赖。提供预编译二进制与源码两种安装方式，附 CLI（pull/use/chat/tui/daemon）与 doctor 调优命令，针对 Intel Arc A770 16GB（acm-g10）设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Safe Rust（#![forbid(unsafe_code)]）+ Level Zero ESIMD，零 SYCL/Python 运行时依赖
- 直接加载 HF Safetensors（AutoRound/MXFP4/NVFP4/GPTQ/FP8/BF16 等），0 B 缓存
- CPU AVX-512/AVX2 MoE 异构推理与 speculative decoding（DFlash/EAGLE-3）
- 预编译 tarball 与 cargo 源码构建两种安装途径

## 适用场景

- 在 Intel Arc A770 上本地运行量化 LLM
- 用 CPU AVX-512/AVX2 执行 MoE 模型推理
- 通过命令行或 TUI 与本地模型对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Pure Safe Rust (`6/8` `#![forbid(unsafe_code)]`) + zero-SYCL Intel Level Zero ESIMD LLM engine for **Intel Arc A770 
> L11: - **Prebuilt**: Download tarball + `xedeek_{acm_g10,bmg_g21}.zebin_pack` from Releases, verify `sha256sum -c SHA256

## 星数曲线

```mermaid
xychart-beta
    title "fdkevin0/XeDeek 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 10
    line [3, 4, 5, 6, 7, 8, 9, 9]
```

2026-12-10 3 → 2026-12-26 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `7392b2a61655` · [字段定义](../../DATASET.md)*
