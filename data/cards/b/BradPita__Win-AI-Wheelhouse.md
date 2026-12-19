# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-18 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者聚合 PyTorch 等库的预编译 wheel 直链**

以 README 表格形式维护的 Windows 平台 AI 相关 Python 轮子链接合集：通过 GitHub Actions 定期自动抓取并整理 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、NATTEN、Triton、bitsandbytes 等库的预编译版本链接，按 Python/PyTorch/CUDA 版本与 CXX11 ABI 列分类呈现，聚合来自 Wildminder、lldacing、mjun0812、Kijai 等多个社区来源的资源。使用方式为按表格匹配环境后复制 .whl 直链执行 pip install；作者声明这是个人学习项目，PyTorch 建议走官方渠道。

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

- GitHub Actions 自动抓取并更新 wheel 链接，按版本/依赖分类
- CXX11 ABI 元数据自动识别与选择指南，含 ABI 检测代码
- 聚合多个社区贡献者的预编译资源并标注来源
- 覆盖 Flash Attention、xformers、SageAttention 2.2/3、SpargeAttn、Nunchaku 等库

## 适用场景

- 在 Windows 上免编译安装 flash-attention、xformers 等难编译的库
- 按 Python/PyTorch/CUDA 版本快速找到匹配的 wheel
- 为 ComfyUI / Stable Diffusion 环境配置依赖

## 场景标签

 · 领域:AI 开发工具/依赖分发

## 证据(README 行号)

> L5:  面向 Windows 平台的 AI 预编译 Python 轮子合集
> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L74: 通过 `pip` 搭配 `.whl` 直链进行安装，建议给 URL 加上引号，防止 shell 解析问题。

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 85 --> 87
    line [86, 86]
```

2026-11-20 86 → 2026-12-19 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `83469d66ee20` · [字段定义](../../DATASET.md)*
