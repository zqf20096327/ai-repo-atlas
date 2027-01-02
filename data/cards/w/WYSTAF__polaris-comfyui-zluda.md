# WYSTAF/polaris-comfyui-zluda

⭐ 11 · Python · 推送 2026-10-10 · [GitHub](https://github.com/WYSTAF/polaris-comfyui-zluda) · 个人维护

**在 Windows 老款 AMD GPU（Polaris/Vega）上运行 ComfyUI**

面向新版 ROCm 已不再支持的 AMD 老卡（RX 470/480/580 等 Polaris 与 Vega）的 Windows 安装脚本集合，通过 ZLUDA 将 CUDA 调用翻译为 ROCm/HIP，配合 lshqqytiger fork 的 ZLUDA、HIP SDK 5.7.1 与带 gfx803/gfx900 内核的补丁版 rocBLAS，使 ComfyUI 可实际使用该 GPU 生成图像。提供 setup.py 一键安装脚本与 run_zluda.bat 启动器，自动检查前置条件、下载约 4 GB 依赖并验证 GPU 可见。限制包括：Python 必须为 3.12、单次分配上限约 2 GB、不支持 3D-VAE 模型与 SageAttention/Triton/xformers 等组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ZLUDA 将 CUDA 调用翻译为 ROCm/HIP，使被官方 ROCm 放弃的 gfx803/gfx900 卡可用
- setup.py 自动检查前置条件、下载依赖、验证 GPU 可见；run_zluda.bat 双击启动
- 修正 ComfyUI 在 DirectML 下硬编码 1 GiB VRAM 的检测问题
- README 记录 RX 580 8GB 上的实测数据与不支持清单

## 适用场景

- 在 RX 580 等老款 AMD 显卡上用 ComfyUI 生成 SD 1.5 图像
- 让 Windows 上不再被 ROCm 支持的 Polaris/Vega 卡参与 AI 绘图
- 排查老卡跑 ComfyUI 时 VRAM 识别与内核编译问题

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: The mechanism is **ZLUDA**, which translates CUDA calls to ROCm/HIP so PyTorch
> L46: - ComfyUI generating images on an RX 580
> L201: ComfyUI  →  ZLUDA (translates CUDA calls)  →  HIP SDK  →  patched rocBLAS  →  your card

## 星数曲线

```mermaid
xychart-beta
    title "WYSTAF/polaris-comfyui-zluda 星数(近 8 点)"
    x-axis ["2026-10-18", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 12
    line [3, 4, 3, 7, 8, 10, 11, 11]
```

2026-10-18 3 → 2027-01-02 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0bb4a80497f7` · [字段定义](../../DATASET.md)*
