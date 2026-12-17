# elementmerc/senbonzakura

⭐ 16 · Python · AGPL-3.0 · 推送 2026-10-26 · [GitHub](https://github.com/elementmerc/senbonzakura) · 个人维护

**开源权重模型去审查（abliteration）编辑与代价测量工具集**

对开源权重语言模型执行文献中称为 abliteration 的拒绝行为移除，并测量该编辑对模型能力的代价。除编辑外提供 score/compass/capability/drift 等测量命令，每个数字带置信区间与对照控制，评估轨道随包内置、支持离线运行（含约 6,200 条有害提示）。以 Python 包分发（Linux/macOS/Windows，Python 3.10–3.14，AGPL-3.0），另有 Colab 笔记本与 Docker 镜像。仓库已归档，开发停止，后续在 senbon.dev 继续；编辑模型需 CUDA 卡（已测尺寸均小于 3B，6 GB 即可），测量命令可在 CPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 移除模型拒绝行为并永久写入权重，附带 ACCEPTABLE-USE.md
- score/compass/capability/drift 等测量命令均输出区间与对照判定
- 内置评估轨道与六个研究语料库，安装后可直接运行
- compass 命令可在 16 核 CPU 上无需 GPU 运行

## 适用场景

- 对开源模型做拒绝行为移除并保留编辑前后对照数据
- 检测去审查编辑是否损伤了模型推理能力
- 在没有 GPU 的机器上复现模型的评估测量

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L24: Senbonzakura removes the refusal behaviour from an open-weight language model, and measures what
> L27: The technique's name in the literature is abliteration, and this page calls it uncensoring
> L84: works, which is every instrument: `compass`, `drift`, `score`, `check`, `doctor`, `convert` and

## 星数曲线

```mermaid
xychart-beta
    title "elementmerc/senbonzakura 星数(近 6 点)"
    x-axis ["2026-10-18", "2026-10-27", "2026-11-06", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 10 --> 17
    line [11, 12, 11, 15, 16, 16]
```

2026-10-18 11 → 2026-12-17 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `04a3d1c724f5` · [字段定义](../../DATASET.md)*
