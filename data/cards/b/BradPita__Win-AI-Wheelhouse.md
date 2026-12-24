# BradPita/Win-AI-Wheelhouse

⭐ 86 · MIT · 推送 2026-12-23 · [GitHub](https://github.com/BradPita/Win-AI-Wheelhouse) · [官网](https://huggingface.co/BradPita/Win-AI-Wheelhouse) · 个人维护 · 中文 README

**为 Windows AI 开发者聚合预编译 wheel 直链的资源仓库**

通过 GitHub Actions 自动抓取并整理 PyTorch、Flash Attention、xformers、SageAttention 等库的 Windows 预编译 wheel，按 Python/PyTorch/CUDA 版本与 CXX11 ABI 元数据分类成表格，用户复制直链用 pip install 安装，免自行编译。另提供 PyTorch 官方安装命令汇总与 CXX11 ABI 检测脚本。定位为个人学习项目，wheel 来自 Wildminder、lldacing、mjun0812、Kijai 等多个社区贡献者。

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
- 按 Python/PyTorch/CUDA 版本与 CXX11 ABI 分类呈现
- 多源聚合社区贡献者的预编译 wheel
- 提供 CXX11 ABI 检测脚本与版本选择指南

## 适用场景

- 在 Windows 上免编译安装 Flash Attention 等扩展库
- 为 ComfyUI/Stable Diffusion 环境匹配依赖版本
- 查找特定 Python/PyTorch/CUDA 组合的预编译轮子

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L41: 本项目作为一个**学习和实践的项目**，在延续 wildminder AI-windows-whl 优秀理念的基础上，尝试通过以下方式提供一些补充：
> L43: - 🤖 **自动化更新**：通过 GitHub Actions 定期自动抓取和更新 wheel 链接
> L74: 通过 `pip` 搭配 `.whl` 直链进行安装，建议给 URL 加上引号，防止 shell 解析问题。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `37acda4a514f` · [字段定义](../../DATASET.md)*
