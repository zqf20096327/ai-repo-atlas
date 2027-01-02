# hoangquan-ai/Efficient-Neural-Architecture-Search

⭐ 5 · Jupyter Notebook · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hoangquan-ai/Efficient-Neural-Architecture-Search) · [官网](https://arxiv.org/abs/1802.03268) · 个人维护 · 中文 README

**ENAS 论文的 PyTorch 复现实现与 10 讲教学笔记本**

对论文《Efficient Neural Architecture Search via Parameter Sharing》(ICML 2018) 的 PyTorch 实现：按共享参数 DAG 超图与 REINFORCE 控制器实现 RNN Cell、Macro/Micro CNN 三类搜索空间，并给出论文超参数与基准表格。附带 10 个由基础到完整的 Jupyter 教学笔记本与 src/ 模块，提供 CPU 可运行的端到端示例（合成数据集上完成搜索、架构派生与从头重训）。安装方式为 git clone 加 pip 安装 requirements.txt，采用 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 RNN Cell、Macro CNN、Micro CNN 三类搜索空间与派生架构流程
- 10 个逐步构建的 Jupyter 教学笔记本
- 提供 CPU 可运行的端到端 ENAS 搜索与重训示例
- README 列出论文各章节对应的公式与超参数实现

## 适用场景

- 在 Penn Treebank/CIFAR-10 上运行 ENAS 架构搜索实验
- 按笔记本逐步学习 ENAS 的公式与实现
- 作为 NAS 相关研究的代码基础进行修改扩展

## 场景标签

`教程课程` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: A clean, modular, beginner-to-intermediate PyTorch implementation of **Efficient Neural Architecture Search (ENAS)*
> L145:  - `run_rnn_enas_demo` & `run_micro_cnn_enas_demo`: Self-contained CPU-friendly demos running full search, archite

## 星数曲线

```mermaid
xychart-beta
    title "hoangquan-ai/Efficient-Neural-Architecture-Search 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-25 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `64a1eca91720` · [字段定义](../../DATASET.md)*
