# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-19 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者聚合预编译 Python wheel 的索引仓库**

通过 GitHub Actions 定期自动抓取、解析并分类展示面向 Windows 平台的 AI 库预编译 wheel 链接，覆盖 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、NATTEN、Triton、bitsandbytes 等，按 Python/PyTorch/CUDA 版本与 CXX11 ABI 列成表格，用户复制直链用 pip install 即可安装，无需本地编译。README 还给出 CXX11 ABI 检测脚本与选择指南。收录条目来自 Wildminder、lldacing、mjun0812、Kijai 等社区贡献者，本项目本身定位为资讯汇整与索引。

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

- GitHub Actions 自动抓取并更新 wheel 链接
- 按 Python/PyTorch/CUDA 版本与 CXX11 ABI 结构化分类展示
- pip install 直链安装，免本地编译
- 提供 CXX11 ABI 检测代码与版本选择指南

## 适用场景

- 在 Windows 上安装 Flash Attention、xformers 等无官方 Windows wheel 的库
- 按本地 Python/PyTorch/CUDA 版本匹配可用的预编译轮子
- 为 ComfyUI/Stable Diffusion 环境快速补齐依赖库

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L41: 本项目作为一个**学习和实践的项目**，在延续 wildminder AI-windows-whl 优秀理念的基础上，尝试通过以下方式提供一些补充：
> L45: - 📖 **结构化呈现**：按版本和依赖关系分类展示，便于查找
> L82: > 在下方 可用轮子 区域按 Python/PyTorch/CUDA 版本找到匹配行，然后复制下载链接放入 `pip install` 命令即可。

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 85 --> 87
    line [86, 86]
```

2026-11-21 86 → 2026-12-20 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `eace52ff020c` · [字段定义](../../DATASET.md)*
