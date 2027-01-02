# fgroo/NoTensorStrata

⭐ 41 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/fgroo/NoTensorStrata) · 个人维护

**面向消费级 AMD RDNA1/2 显卡的 5 款 LLM 本地推理运行时**

Strata（Niko1221，MIT）的分支，针对消费级 AMD RDNA1/2 GPU 调优的 llama.cpp 推理运行时。支持 5 个模型家族（Qwen4 35B-A3B、Qwen3.8-Flash-Next、Muse Glimmer 1.5、NemoChonk、Inkling-2-Mini），提供自包含 TheRock 10.4.0 HIP 运行时包、V2 rocBLAS 调优表、DFlash2 投机解码、NVFP4 KV cache 与视觉输入。README 给出单张 RX 6800 16GB 在 Linux 与 Windows 上的逐模型 prefill/decode 实测数据，含验证指标。仅携带这 5 个模型的调优，其他模型需克隆上游。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 5 个模型家族，附单卡 RX 6800 16GB 的逐模型实测速度与 VRAM 占用
- 自包含 TheRock 10.4.0 运行时包（gfx1010..1032），无需 /opt/rocm 回退
- DFlash2 投机解码、NVFP4 KV cache、默认 256K 上下文、视频/图像输入默认开启
- 交互式 notstrata tune / doctor / migrate 命令与 SHA-256 校验的模型下载

## 适用场景

- 在 RX 6000 系消费级显卡上本地运行支持的 5 个 LLM
- 按 README 实测数据选择量化档位与 KV/VRAM 配置
- Windows 上免编译部署 RDNA1/2 推理环境

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  NoTensorStrata tuned for consumer AMD RDNA1/2 — very fast and fun, but still not very simple.
> L46: - **Recommended defaults (`q40`)** — **NVFP4 KV cache** (`--kv nvfp4`), **RAM KV streaming** (`--kv-resident 32768`
> L77: *Fork of Strata by Niko1221 (MIT). License.*

## 星数曲线

```mermaid
xychart-beta
    title "fgroo/NoTensorStrata 星数(近 18 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 44
    line [5, 7, 11, 13, 14, 17, 18, 20, 24, 28, 29, 31, 35, 36, 39, 40, 41, 41]
```

2026-12-13 5 → 2027-01-02 41（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `77dd6748f484` · [字段定义](../../DATASET.md)*
