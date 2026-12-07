# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-06 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者聚合免编译的 Python wheel 预编译包索引**

以索引/聚合形式组织的 Windows 平台 AI 依赖 wheel 清单：通过 GitHub Actions 定期自动抓取多社区来源的预编译包链接，覆盖 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、Triton、bitsandbytes 等库，按包版本/Python/PyTorch/CUDA/CXX11 ABI 多维表格分类展示，并提供 ABI 一致性检测脚本与选择指南。用户按环境匹配行后用 pip 直链安装，无需本地编译；PyTorch 本体仍建议走官方渠道。定位为个人学习项目，wheel 链接指向第三方托管资源。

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
- 按 Python/PyTorch/CUDA/CXX11 ABI 多维结构化表格分类
- 提供 CXX11 ABI 检测代码与版本选择指南
- pip 直链安装，无需本地编译

## 适用场景

- Windows 上为 ComfyUI / Stable Diffusion 环境装 Flash Attention 等扩展
- 按本机 Python/PyTorch/CUDA 组合查找匹配的预编译 wheel
- 规避本地编译注意力扩展库的环境问题

## 场景标签

`图像生成` `精选清单` · 领域:内容生成

## 证据(README 行号)

> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L45: - 📖 **结构化呈现**：按版本和依赖关系分类展示，便于查找
> L78: pip install "https://huggingface.co/lldacing/flash-attention-windows-wheel/blob/main/flash_attn-2.7.4.post1+cu128to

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `170bb00d6056` · [字段定义](../../DATASET.md)*
