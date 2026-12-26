# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-26 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者聚合预编译 Python wheel 直链的清单**

以目录形式按库（PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、NATTEN、Triton、bitsandbytes 等）和版本组合（Python/PyTorch/CUDA/CXX11 ABI）整理 Windows 平台预编译 wheel 的下载直链，用户复制链接用 pip 安装即可免编译。通过 GitHub Actions 定期自动抓取更新，聚合 Wildminder、lldacing、mjun0812 等多个社区来源，并提供 CXX11 ABI 的检测方法与选择指南。仅收录链接与元数据，不含构建流程。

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

- 按 Python/PyTorch/CUDA/CXX11 ABI 版本组合整理 wheel 下载直链
- GitHub Actions 定期自动抓取与更新链接
- 提供 CXX11 ABI 检测代码与版本选择指南
- 聚合多个社区贡献者的预编译来源并标注出处

## 适用场景

- 在 Windows 上安装 Flash Attention 等无官方 wheel 的库而不自行编译
- 按本机 Python/PyTorch/CUDA 版本查找匹配的预编译包
- 为 ComfyUI、Stable Diffusion 相关环境快速配齐依赖

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5:  面向 Windows 平台的 AI 预编译 Python 轮子合集
> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L45: - 📖 **结构化呈现**：按版本和依赖关系分类展示，便于查找

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 85 --> 87
    line [86, 86]
```

2026-11-27 86 → 2026-12-26 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c1565ed6f489` · [字段定义](../../DATASET.md)*
