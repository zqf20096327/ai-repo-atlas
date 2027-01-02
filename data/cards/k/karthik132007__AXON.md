# karthik132007/AXON

⭐ 17 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/karthik132007/AXON) · [官网](https://www.roviumlabs.me/axon) · 个人维护

**基于 Rust 的 Python notebook 原生 IDE**

用 Rust 与 GPUI 构建的 Python notebook 原生 IDE：连接本地 Jupyter kernel 运行代码，通过 Pyrefly 提供跨 cell 的类型提示，内置 Lens 检查 PyTorch 训练步骤中的张量与梯度。提供安装包与源码构建两种获取方式，源码开发需安装 Rust、uv 及系统原生依赖。项目处于早期开发阶段，Linux 为主要平台，Apple Silicon macOS 与 Windows x64 为实验性支持。运行 cell 时默认在本地保存运行历史。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 运行于本地 Jupyter kernel 的 notebook IDE
- Pyrefly 提供跨 cell 类型提示
- Lens 检查 PyTorch 训练中的张量、梯度与 autograd 链接
- 提供 GitHub Releases 安装包与源码构建路径

## 适用场景

- 在本地 notebook 中运行 Python 与 PyTorch 训练代码
- 调试训练步骤时查看张量、激活分布与梯度
- 在 Linux 桌面上获得 notebook 原生编辑体验

## 场景标签

 · 领域:开发工具/深度学习

## 证据(README 行号)

> L3: AXON is a native IDE for Python notebooks, built with Rust and GPUI. Run code in a local Jupyter kernel, get type hi
> L10: AXON is in early development. Linux is the primary platform. Apple Silicon macOS and Windows x64 support are experi

## 星数曲线

```mermaid
xychart-beta
    title "karthik132007/AXON 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2027-01-01 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6937a99003f9` · [字段定义](../../DATASET.md)*
