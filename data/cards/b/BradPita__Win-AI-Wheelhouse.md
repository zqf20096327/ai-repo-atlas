# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-11-29 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者聚合免编译 PyTorch 系预编译 wheel**

一个面向 Windows 平台的 AI 相关 Python 轮子索引仓库：通过 GitHub Actions 定期自动抓取 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、NATTEN、Triton、bitsandbytes 等库的预编译 wheel 链接，按包版本、Python/PyTorch/CUDA 版本与 CXX11 ABI 标志分类成表，多源聚合自 Wildminder、lldacing、mjun0812、Kijai 等社区贡献者。用户按表格匹配环境后复制直链用 pip 安装；README 另提供 CXX11 ABI 检测脚本与选择指南，并说明 PyTorch 本体建议走官方渠道。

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

- GitHub Actions 自动抓取与更新 wheel 链接，多源聚合社区预编译资源
- 按 Python/PyTorch/CUDA 版本与 CXX11 ABI 结构化分类展示
- 提供 CXX11 ABI 检测代码与 wheel 选择指南
- 免编译，复制 .whl 直链即可 pip 安装

## 适用场景

- 在 Windows 上为 ComfyUI/Stable Diffusion 环境安装匹配的注意力库 wheel
- 按本地 Python/PyTorch/CUDA 版本查找对应预编译包链接
- 排查 PyTorch 与扩展库 CXX11 ABI 不一致导致的崩溃

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5:  面向 Windows 平台的 AI 预编译 Python 轮子合集
> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L124: ## 🟦 可用轮子

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-13", "2026-11-19", "2026-11-30"]
    y-axis "stars" 83 --> 87
    line [85, 84, 85, 86, 86]
```

2026-10-28 85 → 2026-11-30 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `c3ef6a4af86f` · [字段定义](../../DATASET.md)*
