# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-24 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者聚合预编译 wheel 的目录仓库**

按版本（Python/PyTorch/CUDA/CXX11 ABI）组织表格，收录 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、Nunchaku、NATTEN、Triton、bitsandbytes 等库的 Windows 预编译 wheel 下载直链；通过 GitHub Actions 定期自动抓取更新，聚合 Wildminder、lldacing、mjun0812、Kijai 等多来源资源，并提供 CXX11 ABI 检测脚本与选择指南。本仓库本身不发布包，用户用 pip 安装直链 wheel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 自动抓取并按版本/依赖分类展示 wheel 链接
- 多来源聚合：Wildminder、lldacing、mjun0812、Kijai、BradPita 等贡献者的预编译资源
- 提供 CXX11 ABI 检测代码与逐档选择指南
- 收录 SageAttention、Nunchaku、NATTEN、Triton、bitsandbytes 等多库

## 适用场景

- 在 Windows 上安装 Flash Attention、SageAttention 等无官方 wheel 的库
- 为 ComfyUI / Stable Diffusion 环境匹配 PyTorch/CUDA 对应的扩展 wheel
- 按 CXX11 ABI 标记排查扩展库与 PyTorch 的链接兼容性

## 场景标签

 · 领域:开发工具/包分发

## 证据(README 行号)

> L5:  面向 Windows 平台的 AI 预编译 Python 轮子合集
> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L45: - 📖 **结构化呈现**：按版本和依赖关系分类展示，便于查找

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 85 --> 87
    line [86, 86]
```

2026-11-26 86 → 2026-12-25 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0ae8405b4c25` · [字段定义](../../DATASET.md)*
