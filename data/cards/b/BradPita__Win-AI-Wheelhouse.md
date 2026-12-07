# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-06 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者提供免编译预编译 wheel 的集中仓库**

通过 GitHub Actions 定期自动抓取并聚合 Windows 平台的预编译 Python 轮子，收录 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、Nunchaku、Triton、bitsandbytes 等；按包版本、Python/PyTorch/CUDA 版本及 CXX11 ABI 结构化列表呈现，用户以 pip 搭配 .whl 直链安装。README 提供 ABI 检测脚本与选择指南，声明为个人学习项目，wheel 来自多个社区贡献者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 定期自动抓取与更新 wheel 链接
- 多源聚合社区预编译资源（Wildminder、lldacing、mjun0812 等）
- 按 Python/PyTorch/CUDA/CXX11 ABI 结构化分类展示
- 提供 ABI 检测代码与 wheel 快速选择指南

## 适用场景

- Windows 上安装 Flash Attention 等编译困难库
- 为 ComfyUI / Stable Diffusion 配置依赖环境
- 按本地 Python/PyTorch/CUDA 版本查找匹配 wheel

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
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-19", "2026-12-07"]
    y-axis "stars" 83 --> 87
    line [85, 84, 85, 86, 86]
```

2026-11-07 85 → 2026-12-07 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6b5d2f35f82c` · [字段定义](../../DATASET.md)*
