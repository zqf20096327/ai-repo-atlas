# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-30 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者聚合预编译 wheel 直链，免编译安装**

面向 Windows 平台的 AI 相关 Python wheel 聚合仓库，收录 PyTorch、Torchaudio、Flash Attention、xformers、SageAttention、Nunchaku 等库的预编译版本直链，按 Python/PyTorch/CUDA 版本与 CXX11 ABI 标记分类成表格。通过 GitHub Actions 定期自动抓取更新，整合 Wildminder、lldacing、mjun0812 等多个社区贡献者的预编译资源。README 提供 pip 直链安装示例、CXX11 ABI 检测脚本与版本选择指南，wheel 本身来自第三方来源。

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

- GitHub Actions 定期自动抓取和更新 wheel 链接
- 按 Python/PyTorch/CUDA 版本和 CXX11 ABI 结构化分类
- 提供 ABI 检测脚本与 wheel 快速选择指南
- 聚合多社区贡献者的预编译资源直链

## 适用场景

- 在 Windows 上免编译安装 Flash Attention、xformers 等扩展
- 为 ComfyUI / Stable Diffusion 环境匹配对应 PyTorch 版本的 wheel
- 排查 PyTorch 与扩展库 CXX11 ABI 不一致导致的崩溃问题

## 场景标签

 · 领域:开发工具/Python 分发基础设施

## 证据(README 行号)

> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L5:  面向 Windows 平台的 AI 预编译 Python 轮子合集
> L82: > 在下方 可用轮子 区域按 Python/PyTorch/CUDA 版本找到匹配行，然后复制下载链接放入 `pip install` 命令即可。

## 星数曲线

```mermaid
xychart-beta
    title "BradPita/Win-AI-Wheelhouse 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 85 --> 87
    line [86, 86]
```

2026-12-01 86 → 2026-12-31 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9b770b45bde5` · [字段定义](../../DATASET.md)*
