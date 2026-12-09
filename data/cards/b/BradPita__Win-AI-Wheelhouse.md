# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-07 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者聚合免编译预编译 Python 轮子链接**

面向 Windows 平台用户的预编译 Python wheel 链接聚合仓库：通过 GitHub Actions 定期自动抓取 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、Triton、bitsandbytes 等库的社区预编译资源，按 Python/PyTorch/CUDA 版本与 CXX11 ABI 分类表格化展示，提供 pip 直链安装命令与 ABI 检测脚本。作者说明其定位为个人学习项目，灵感来自 wildminder/AI-windows-whl；轮子本身来自多个社区贡献者，非本仓库编译。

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

- GitHub Actions 自动抓取并更新 wheel 链接，按版本/CXX11 ABI 结构化分类
- 收录 PyTorch、Flash Attention、xformers、SageAttention、Nunchaku、Triton 等多库的 Windows 轮子索引
- 提供 CXX11 ABI 检测代码与选择指南
- pip 直链安装方式，无需本地编译

## 适用场景

- 在 Windows 上为 ComfyUI/Stable Diffusion 环境找匹配的预编译扩展轮子
- 按 Python/PyTorch/CUDA 版本组合查找可用的 wheel 下载链接
- 排查 PyTorch 与扩展库的 CXX11 ABI 匹配问题

## 场景标签

 · 领域:开发工具/依赖分发

## 证据(README 行号)

> L41: 本项目作为一个**学习和实践的项目**，在延续 wildminder AI-windows-whl 优秀理念的基础上，尝试通过以下方式提供一些补充：
> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L45: - 📖 **结构化呈现**：按版本和依赖关系分类展示，便于查找

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-19", "2026-12-09"]
    y-axis "stars" 83 --> 87
    line [84, 85, 86, 86]
```

2026-11-10 84 → 2026-12-09 86（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `118429fb8bdf` · [字段定义](../../DATASET.md)*
