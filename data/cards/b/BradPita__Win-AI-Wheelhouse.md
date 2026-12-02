# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-11-30 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者提供免编译的预编译 Python 轮子集合仓库**

以仓库形式集中收录 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、Nunchaku、Triton、bitsandbytes 等库的 Windows 预编译 wheel 链接，用户无需自行编译，按 Python/PyTorch/CUDA/CXX11 ABI 版本对照表查找后用 pip 安装直链。通过 GitHub Actions 定期自动抓取更新，聚合 Wildminder、lldacing、mjun0812、Kijai 等多个社区来源，并提供 CXX11 ABI 检测脚本与选择指南。项目自称学习实践性质，依赖 Python 3.9-3.14。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 按 Python/PyTorch/CUDA/CXX11 ABI 版本分类的 wheel 对照表
- GitHub Actions 自动抓取与更新 wheel 链接
- 多社区来源聚合（Wildminder、lldacing、mjun0812、Kijai 等）
- 提供 CXX11 ABI 检测代码与匹配指南

## 适用场景

- 在 Windows 上安装 Flash Attention、xformers 等无官方 wheel 的库
- 为 ComfyUI / Stable Diffusion 环境快速补齐依赖
- 按自己的 Python/PyTorch/CUDA 组合查找匹配的预编译版本

## 场景标签

 · 领域:开发工具/依赖分发

## 证据(README 行号)

> L5:  面向 Windows 平台的 AI 预编译 Python 轮子合集
> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L45: - 📖 **结构化呈现**：按版本和依赖关系分类展示，便于查找

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 5 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-11-13", "2026-11-19", "2026-12-02"]
    y-axis "stars" 83 --> 87
    line [85, 84, 85, 86, 86]
```

2026-10-30 85 → 2026-12-02 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f38b3465aaf6` · [字段定义](../../DATASET.md)*
