# istitov/stuff

⭐ 50 · Shell · GPL-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/istitov/stuff) · [官网](https://istitov.github.io/stuff/) · 个人维护

**面向 Gentoo 用户的 ebuild 覆盖层：打包本地 AI、科学计算等软件**

一个 Gentoo Portage ebuild 覆盖层，将上游难以打包的软件以依赖可解析、可 emerge 管理的形式提供。范围包括本地 LLM 运行时与代理（llama-cpp、ollama、llama-swap、aichat 等）、AMD Ryzen-AI/NPU 与 ROCm/CUDA 栈、PyTorch/ONNX 生态、语音/生成式 AI 包，以及材料科学（HyperSpy、Mantid、XAFS）、pf-sources 内核、TeX Live、Qt5 镜像等非 AI 内容。通过 eselect repository 启用后以 emerge 同步安装，包以 ~amd64 为主并有部分 ~arm64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 eselect repository + emerge 接入，GitHub/GitLab/Codeberg 三镜像自动同步
- 打包 NPU 驱动与 LLM 运行时（fastflowlm、xdna-driver、llama-cpp、ollama）及 systemd/openrc 服务文件
- 提供 ROCm 源码构建补充包与 zluda（AMD GPU 上的 CUDA 兼容运行时）
- 除 AI 外还覆盖材料科学分析、TeX Live 与 Qt5 LTS 镜像

## 适用场景

- 在 Gentoo 上以包管理器方式安装 ollama/llama.cpp 等本地 LLM 运行时
- 为 AMD Ryzen AI NPU 或 ROCm GPU 搭建推理环境
- 安装 HyperSpy、Mantid 等::-gentoo 缺失的科学分析软件
- 继续使用已被 ::gentoo 移除的 Qt5 依赖包

## 场景标签

 · 领域:操作系统/软件打包

## 证据(README 行号)

> L3: A Gentoo ebuild overlay that
> L11: No single flagship — a curated, multi-niche overlay. The front-door slices:
> L13: - **Local AI & GPU compute** — AMD Ryzen-AI / NPU, AMD ROCm, NVIDIA CUDA,

## 星数曲线

```mermaid
xychart-beta
    title "istitov/stuff 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-19", "2026-11-21", "2026-11-26", "2026-12-06"]
    y-axis "stars" 46 --> 51
    line [47, 48, 49, 50, 50]
```

2026-11-10 47 → 2026-12-06 50（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `e719e4536cf8` · [字段定义](../../DATASET.md)*
