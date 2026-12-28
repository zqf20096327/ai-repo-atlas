# wildersa/ComfyUI-Intel-Arc-XPU

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/wildersa/ComfyUI-Intel-Arc-XPU) · 个人维护

**给 ComfyUI 用户提供 Intel Arc GPU 加速与显存管理的扩展**

一个 ComfyUI custom-node 扩展，不改核心文件，打包预编译的 Windows Intel GPU 运行时（omni_xpu_kernel、comfy-kitchen XPU 后端、CUTE attention）与 DynamicVRAM 主机内存暂存，用于在 Intel Arc 显卡上运行 ComfyUI 生成工作流并缓解约 20 GB 级模型的显存不足。兼容性实验性：主要在 Windows 11 x64 + Arc Pro B70 + Python 3.13 + torch 2.13.0+xpu 上验证，其他 SKU 含防御性保护但未经硬件验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 免编译：打包预编译 XPU 内核与 .whl，PowerShell 一键安装
- DynamicVRAM 用主机内存暂存权重以避免 OOM
- 版本不匹配时自动禁用自身并回退到原版 ComfyUI
- 提供 OmniXPU Status 节点与日志签名排查表

## 适用场景

- 在 Intel Arc 显卡上跑 ComfyUI 文生图/文生视频工作流
- 大模型（LTX、WAN 2.2、FLUX、Qwen Image）跑不动时缓解显存不足
- 从 NVIDIA 环境迁移工作流到 Intel GPU 时排查 CUDA-only 节点

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Plug-and-play GPU acceleration and smart VRAM/RAM memory management for ComfyUI on Intel Arc graphics cards (Windo
> L5: `ComfyUI-Intel-Arc-XPU` is a standard ComfyUI custom-node extension (**zero core ComfyUI files modified**) packaged 
> L12: > **Hardware & Compatibility Scope (Experimental):** Validated primarily on **Windows 11 x64** with **Intel Arc Pro

## 星数曲线

```mermaid
xychart-beta
    title "wildersa/ComfyUI-Intel-Arc-XPU 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-27", "2026-12-28"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-18 4 → 2026-12-28 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f82c09eb2e0a` · [字段定义](../../DATASET.md)*
