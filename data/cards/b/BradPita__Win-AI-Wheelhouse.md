# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-26 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者聚合预编译 Python wheel 链接的索引仓库**

一个通过 GitHub Actions 定期自动抓取和更新的 Windows 平台 AI 库预编译 wheel 链接合集，覆盖 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、NATTEN、Triton、bitsandbytes 等库，按 Python/PyTorch/CUDA 版本和 CXX11 ABI 分类列表呈现，用户复制直链配合 pip install 即可安装，无需自行编译。仓库自述为个人学习和实践项目，受 wildminder AI-windows-whl 项目启发，wheel 来自 Wildminder、lldacing、mjun0812、BradPita、Kijai 等多位社区贡献者。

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

- GitHub Actions 定期自动抓取和更新 wheel 链接（多源聚合）
- 按 Python/PyTorch/CUDA 版本及 CXX11 ABI 结构化分类
- pip 搭配 .whl 直链安装，免编译
- 提供 CXX11 ABI 检测脚本与 wheel 选择指南

## 适用场景

- 在 Windows 上为 ComfyUI/Stable Diffusion 环境安装匹配版本的注意力扩展库
- 按 Python、PyTorch、CUDA 版本快速查找对应预编译 wheel 直链
- 核对 PyTorch CXX11 ABI 后选取兼容的 wheel 版本

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L45: - 📖 **结构化呈现**：按版本和依赖关系分类展示，便于查找
> L82: > 在下方 可用轮子 区域按 Python/PyTorch/CUDA 版本找到匹配行，然后复制下载链接放入 `pip install` 命令即可。

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 85 --> 87
    line [86, 86]
```

2026-11-28 86 → 2026-12-27 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `39f65b2035f8` · [字段定义](../../DATASET.md)*
