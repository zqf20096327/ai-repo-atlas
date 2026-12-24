# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-23 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者聚合免编译 PyTorch 生态 wheel 的目录**

以 wheel 链接目录形式组织的 Windows 平台 AI 库预编译资源索引，按 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、Nunchaku、Triton、bitsandbytes 等分类，逐条标注 Python/PyTorch/CUDA 版本与 CXX11 ABI 元数据。通过 GitHub Actions 自动抓取多来源（Wildminder、lldacing、mjun0812、Kijai 等）的预编译资源并更新链接。用户按环境匹配后用 pip 安装 .whl 直链，无需本地编译。项目自述为个人学习项目，PyTorch 本体建议走官方渠道。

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

- GitHub Actions 定期自动抓取并更新 wheel 链接
- 按 Python/PyTorch/CUDA 版本和 CXX11 ABI 结构化分类展示
- CXX11 ABI 检测代码与快速选择指南
- 覆盖 Flash Attention、xformers、SageAttention、Nunchaku 等库的 Windows wheel

## 适用场景

- 在 Windows 上为 ComfyUI/Stable Diffusion 环境装 Flash Attention 等扩展
- 按本地 Python/PyTorch/CUDA 版本查找匹配的预编译 wheel
- 避免在 Windows 上自行编译 CUDA 扩展

## 场景标签

 · 领域:AI 开发工具/依赖分发

## 证据(README 行号)

> L5:  面向 Windows 平台的 AI 预编译 Python 轮子合集
> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L45: - 📖 **结构化呈现**：按版本和依赖关系分类展示，便于查找

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 85 --> 87
    line [86, 86]
```

2026-11-25 86 → 2026-12-24 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c6160b826d24` · [字段定义](../../DATASET.md)*
