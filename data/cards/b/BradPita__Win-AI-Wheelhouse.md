# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-17 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**Windows AI 开发者的预编译 wheel 链接聚合仓库**

以 README 表格形式集中整理 Windows 平台可用的预编译 Python wheel 下载直链，覆盖 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、Nunchaku、Triton、bitsandbytes 等库，按 Python/PyTorch/CUDA 版本与 CXX11 ABI 标注分类。通过 GitHub Actions 定期自动抓取更新链接，多源聚合社区贡献者的预编译资源，用户按环境匹配后用 pip 直链安装，免去本地编译。项目自述为个人学习性质，PyTorch 部分仍建议走官方渠道。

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

- GitHub Actions 自动抓取更新 wheel 链接
- 按 Python/PyTorch/CUDA 版本与 CXX11 ABI 结构化分类
- 聚合 Wildminder、lldacing、mjun0812、Kijai 等多个社区预编译来源
- 提供 CXX11 ABI 检测代码与 wheel 选择指南

## 适用场景

- 在 Windows 上为 ComfyUI/Stable Diffusion 环境安装 flash-attention 等扩展
- 按本地 Python 与 CUDA 版本快速找到匹配的预编译 wheel
- 避免在 Windows 上自行编译 AI 扩展库

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5:  面向 Windows 平台的 AI 预编译 Python 轮子合集
> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L44: - 📊 **多源聚合**：整合来自不同社区贡献者的预编译资源

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-17"]
    y-axis "stars" 84 --> 87
    line [85, 86, 86]
```

2026-11-18 85 → 2026-12-17 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6d468dec54fe` · [字段定义](../../DATASET.md)*
