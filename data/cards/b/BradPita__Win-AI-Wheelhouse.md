# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-17 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**Windows AI 开发者的预编译 Python wheel 集中目录**

面向 Windows 平台的 AI 预编译 Python 轮子聚合仓库：收录 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、Triton、bitsandbytes 等库的 Windows wheel 下载直链，按 Python/PyTorch/CUDA 版本与 CXX11 ABI 分类列表呈现。通过 GitHub Actions 定期自动抓取更新链接，整合多个社区贡献者的预编译资源。用户按版本匹配后用 pip 配合 .whl 直链安装，无需本地编译；需自行核对 PyTorch 与扩展库的 CXX11 ABI 一致性。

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

- 聚合 Flash Attention、xformers、SageAttention 等库的 Windows wheel 直链
- GitHub Actions 定期自动抓取与更新 wheel 链接
- 按 Python/PyTorch/CUDA 版本与 CXX11 ABI 分类列表
- pip 配合 .whl 直链安装，免编译

## 适用场景

- 在 Windows 上为 PyTorch 环境安装 Flash Attention 等扩展而无需本地编译
- 按 Python/CUDA 版本查找匹配的预编译 wheel
- 为 ComfyUI / Stable Diffusion 环境配置依赖库

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5:  面向 Windows 平台的 AI 预编译 Python 轮子合集
> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L74: 通过 `pip` 搭配 `.whl` 直链进行安装，建议给 URL 加上引号，防止 shell 解析问题。

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 85 --> 87
    line [86, 86]
```

2026-11-19 86 → 2026-12-18 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ec6ac121ff64` · [字段定义](../../DATASET.md)*
