# istitov/stuff

⭐ 53 · Shell · GPL-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/istitov/stuff) · [官网](https://istitov.github.io/stuff/) · 个人维护

**面向 Gentoo 用户的 ebuild overlay：打包 AI、工具与科学软件**

一个 Gentoo Portage overlay，将难以打包的软件以 ebuild 形式纳入 emerge 管理，覆盖本地 AI 与 GPU 计算（AMD Ryzen-AI/NPU、ROCm、CUDA、LLM 运行时）、材料科学分析（SAXS/SANS/XAFS/XRD、电镜、微磁学）、pf-sources 内核、TeX Live 与 Qt5 镜像等。包以源码构建为主，或在有维护的二进制分发渠道时打包上游二进制。主要面向 ~amd64，~arm64 覆盖在增长；通过 eselect-repository 启用，提供 GitHub/GitLab/Codeberg 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 AMD Ryzen-AI/NPU 栈（XDNA 驱动、XRT、FastFlowLM、Lemonade SDK）
- 打包 llama.cpp、Ollama、vLLM、llama-swap 等本地 LLM 运行时与代理
- 包含 Whisper.cpp、sherpa-onnx、pyannote 等语音栈与 PyTorch/ONNX 生态
- 覆盖 ROCm 补充包、CUDA 绑定、RAPIDS 与 ComfyUI 等生成式 AI 应用

## 适用场景

- 在 Gentoo 上用 emerge 管理本地 LLM 运行时而非手动构建
- 为 AMD NPU/ROCm 硬件配置本地推理工具链
- 安装 Gentoo 官方仓库缺失的科学计算与衍射分析软件
- 在 Portage 内维护 TeX Live 与 Qt5 包

## 场景标签

 · 领域:操作系统/软件包生态（AI 与科学软件打包）

## 证据(README 行号)

> L3: A Gentoo ebuild overlay that
> L13: - **Local AI & GPU compute** — AMD Ryzen-AI / NPU, AMD ROCm, NVIDIA CUDA,
> L76: - `sci-misc/llama-cpp` —

## 星数曲线

```mermaid
xychart-beta
    title "istitov/stuff 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-25", "2027-01-02"]
    y-axis "stars" 49 --> 53
    line [50, 51, 52, 52]
```

2026-12-03 50 → 2027-01-02 52（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8ed061268233` · [字段定义](../../DATASET.md)*
