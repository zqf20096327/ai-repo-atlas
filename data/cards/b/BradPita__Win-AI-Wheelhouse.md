# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2027-01-01 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者集中收录预编译 Python wheel 的索引仓库**

该项目以清单形式聚合面向 Windows 平台的 AI 相关库预编译 wheel：通过 GitHub Actions 自动抓取并更新链接，按库（PyTorch、Torchaudio、Flash Attention、xformers、SageAttention 等）、Python 版本、PyTorch 版本、CUDA 版本与 CXX11 ABI 组合成表格展示。README 给出 pip 直链安装示例与 ABI 检测/选择指南；PyTorch 部分建议优先走官方渠道，仓库本体不编译代码，仅链接来自 Wildminder、lldacing、mjun0812 等社区来源的 wheel。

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

- GitHub Actions 自动抓取并更新 wheel 链接
- 按 Python/PyTorch/CUDA/CXX11 ABI 版本分类的结构化表格
- 提供 CXX11 ABI 检测脚本与 wheel 选择指南
- 覆盖 Flash Attention、xformers、SageAttention、Triton、bitsandbytes 等库

## 适用场景

- 在 Windows 上无需自行编译即可安装 Flash Attention 等扩展
- 按本地 Python/PyTorch/CUDA 版本查找匹配的 wheel
- 排查 PyTorch 与扩展库 CXX11 ABI 不一致导致的安装问题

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
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 85 --> 87
    line [86, 86]
```

2026-12-03 86 → 2027-01-02 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fa95704ffeb0` · [字段定义](../../DATASET.md)*
