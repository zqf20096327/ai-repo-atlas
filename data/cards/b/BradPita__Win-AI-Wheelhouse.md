# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-20 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 用户提供 PyTorch 等库的预编译 wheel 索引**

以 GitHub 仓库形式聚合面向 Windows 平台的预编译 Python wheel 链接，覆盖 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、Nunchaku、Triton、bitsandbytes 等库。通过 GitHub Actions 定期自动抓取更新链接，按 Python/PyTorch/CUDA 版本与 CXX11 ABI 列分类展示，用户复制链接用 pip install 直链安装。README 附 CXX11 ABI 检测脚本与版本选择指南；项目自述为个人学习性质，多来源 wheel 由社区贡献者提供。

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

- 自动抓取并按版本/依赖分类展示的 wheel 链接表
- 覆盖 Flash Attention、xformers、SageAttention、Nunchaku、Triton 等 Windows 预编译轮子
- 提供 CXX11 ABI 检测代码与匹配选择指南
- pip 直链安装，无需本地编译

## 适用场景

- Windows 上给 ComfyUI / Stable Diffusion 环境装 Flash Attention 等扩展
- 按自己的 Python/PyTorch/CUDA 版本找到匹配的预编译 wheel
- 确认 PyTorch 的 CXX11 ABI 后选择兼容的轮子版本

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5:  面向 Windows 平台的 AI 预编译 Python 轮子合集
> L41: 本项目作为一个**学习和实践的项目**，在延续 wildminder AI-windows-whl 优秀理念的基础上，尝试通过以下方式提供一些补充：
> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 85 --> 87
    line [86, 86]
```

2026-11-22 86 → 2026-12-21 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7f77da775cbb` · [字段定义](../../DATASET.md)*
