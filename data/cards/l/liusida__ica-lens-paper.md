# liusida/ica-lens-paper

⭐ 61 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/liusida/ica-lens-paper) · [官网](https://liusida.github.io/ica-lens-paper/) · 组织维护 · 中文 README

**基于 ICA 的 LLM 激活可解释性分析工具库**

用独立成分分析（ICA）解释语言模型激活值的 Python 库，附带 CLI。支持分析单句与对话（自动应用 chat template），在 Jupyter/Colab 中显示 token 级交互式结果，可导出为独立 HTML；提供 steering 功能（加性偏移与 clamp 干预）与 PyTorch FastICA 实现（不依赖 SciPy/scikit-learn），支持分块拟合以控制内存。可自行拟合 Lens 并将组件画像发布到 Hugging Face。相关论文以 arXiv 预印本形式给出引用信息。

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

- 用 ICA 拟合 LLM 激活，比 SAE 字典计算开销更低的自我声明
- token 级交互式分析视图，可保存为独立 HTML
- steering：加性偏移与 clamp 坐标干预，作用于生成或全 prompt
- 自带 PyTorch FastICA 实现，分块拟合约束内存；支持发布到 Hugging Face

## 适用场景

- 查看语言模型在具体输入上的 token 级激活成分
- 对指令模型做激活方向层面的 steering 实验
- 拟合自己的 Lens 并发布为 Hugging Face 模型仓库供他人复用

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: ICA Lens interprets language-model activations with Independent Component
> L105: ICA Lens includes a PyTorch FastICA implementation and does not depend on

## 星数曲线

```mermaid
xychart-beta
    title "liusida/ica-lens-paper 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-29"]
    y-axis "stars" 54 --> 62
    line [56, 57, 58, 55, 59, 60, 61, 61]
```

2026-10-27 56 → 2026-11-29 61（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3e565ef77bca` · [字段定义](../../DATASET.md)*
