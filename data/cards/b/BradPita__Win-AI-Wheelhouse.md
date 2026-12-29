# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-27 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者聚合预编译 Python wheel 的索引仓库**

通过 GitHub Actions 自动抓取并整理 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention 等库在 Windows 平台的预编译 wheel 链接，按包版本、Python 版本、PyTorch 版本、CUDA 版本与 CXX11 ABI 元数据分类成表。用户按环境匹配后复制直链用 pip 安装，免本地编译。README 另附 CXX11 ABI 检测脚本与选择指南，并收录 PyTorch 官方安装命令。项目自述为学习实践性质，依赖社区贡献者的预编译资源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- GitHub Actions 自动抓取与更新 wheel 链接
- 按 Python/PyTorch/CUDA/CXX11 ABI 版本分类的对照表
- 提供 CXX11 ABI 检测脚本与选择指南
- 聚合多个社区来源（Wildminder、lldacing、Kijai 等）的预编译资源

## 适用场景

- 在 Windows 上安装 flash-attention 等无官方 wheel 的库而不必自行编译
- 按本地 Python/PyTorch/CUDA 版本查找匹配的 wheel
- 为 ComfyUI/Stable Diffusion 环境配置依赖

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
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 85 --> 87
    line [86, 86]
```

2026-11-30 86 → 2026-12-29 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `62099e66db37` · [字段定义](../../DATASET.md)*
