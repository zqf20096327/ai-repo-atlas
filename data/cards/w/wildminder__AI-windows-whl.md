# wildminder/AI-windows-whl

⭐ 892 · 推送 2026-12-20 · [GitHub](https://github.com/wildminder/AI-windows-whl) · [官网](https://wildminder.github.io/AI-windows-whl/) · 个人维护

**为 Windows 用户提供难以安装的 AI/ML 库预编译 whl 集合**

该仓库收录 Windows 平台缺少官方预编译包的 AI/ML Python 库（Flash Attention、xformers、SageAttention、NATTEN、triton Windows fork、bitsandbytes 等）的预编译 .whl 链接，按 Python/PyTorch/CUDA 版本以表格列出，用户通过 pip 直接 URL 安装；另提供网页版搜索页。目标用户是 Windows 上的 ComfyUI 社区及 PyTorch 用户，避免从源码编译。README 同时给出多版本 PyTorch 的官方安装命令对照表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 Flash Attention、xformers、SageAttention、NATTEN、triton、bitsandbytes 等库的 Windows 预编译 whl 链接
- 按 Python/PyTorch/CUDA 版本与 CXX11 ABI 选项列表格供匹配
- 提供 GitHub Pages 搜索页查找所需包
- 附带 PyTorch 稳定版与 nightly 各 CUDA 版本的 pip 安装命令

## 适用场景

- 在 Windows 上为 ComfyUI 安装 flash-attention 等编译困难的依赖
- 按本机 Python/CUDA 版本找到匹配的 whl 直接 pip 安装
- 查阅不同 CUDA 版本的 PyTorch 安装命令

## 场景标签

 · 领域:AI 开发工具/依赖分发

## 证据(README 行号)

> L5:  A curated collection of pre-compiled Python wheels for difficult-to-install AI/ML libraries on Windows.
> L43: This repository was created to address a common pain point for AI enthusiasts and developers on the Windows platfor
> L45: The goal here is to provide a centralized, up-to-date collection of direct links to pre-compiled `.whl` files for t

## 星数曲线

```mermaid
xychart-beta
    title "wildminder/AI-windows-whl 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-21", "2026-12-22"]
    y-axis "stars" 885 --> 894
    line [886, 888, 889, 890, 891, 892, 893, 892, 892]
```

2026-11-23 886 → 2026-12-22 892（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `34396e2dad35` · [字段定义](../../DATASET.md)*
