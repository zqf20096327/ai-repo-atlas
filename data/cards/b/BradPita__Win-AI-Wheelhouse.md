# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-11-27 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者聚合免编译的预编译 Python wheel 清单**

通过 GitHub Actions 定期自动抓取并整理面向 Windows 平台的预编译 Python wheel 链接，收录 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、NATTEN、Triton、bitsandbytes 等库，按 Python/PyTorch/CUDA 版本与 CXX11 ABI 分类制表，用户复制直链配合 pip install 使用，无需本地编译。项目自述为学习实践项目，wheel 来自 Wildminder、lldacing、mjun0812、Kijai 等多个社区贡献者。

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

- GitHub Actions 自动抓取并更新 wheel 链接（多源聚合）
- 按 Python/PyTorch/CUDA 版本与 CXX11 ABI 结构化分类表格
- pip 搭配 .whl 直链安装，免编译

## 适用场景

- 在 Windows 上安装 Flash Attention 等无官方 Windows wheel 的库
- 为 ComfyUI/Stable Diffusion 环境匹配对应 CUDA 与 PyTorch 版本的依赖 wheel
- 按 CXX11 ABI 说明排查 PyTorch 扩展库的 ABI 一致性问题

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5:  面向 Windows 平台的 AI 预编译 Python 轮子合集
> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L45: - 📖 **结构化呈现**：按版本和依赖关系分类展示，便于查找

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-11-08", "2026-11-13", "2026-11-19", "2026-11-28"]
    y-axis "stars" 83 --> 87
    line [85, 84, 85, 86, 86]
```

2026-10-26 85 → 2026-11-28 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `89b1e43718fc` · [字段定义](../../DATASET.md)*
