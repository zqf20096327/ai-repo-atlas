# benchopt/benchmark_tsfm

⭐ 20 · Python · 推送 2026-12-09 · [GitHub](https://github.com/benchopt/benchmark_tsfm) · 组织维护

**基于 benchopt 的时间序列基础模型评测基准**

基于 benchopt 框架构建的时间序列基础模型（TSFM）基准：在多类数据集与任务上评测模型表现，任务覆盖分类、预测、异常检测与事件检测，模态包括单变量、多变量、EEG 等，序列长度多样。通过 benchopt CLI 运行基准，可用参数限定求解器与数据集；开发模式下依赖声明在各组件的 requirements 属性中，需 conda 环境配合 benchopt install 安装后用 pytest 运行测试套件，pyproject.toml 配置 pyright 类型检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖分类、预测、异常检测、事件检测四类任务
- 支持单变量/多变量/EEG 等多样模态与可变序列长度
- benchopt run 支持按求解器与数据集限定评测范围
- 声明式依赖管理：objective/dataset/solver 各自带 requirements

## 适用场景

- 在自己的数据集和任务上评测时间序列基础模型
- 用统一流程对比不同 TSFM 求解器的表现
- 为 TSFM 相关研究复现基准实验

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: This benchmark evaluates the performance of various time series foundation models (TSFM) on a range of datasets and 
> L6: The goal is to provide a benchmark that evaluate the models on:

## 星数曲线

```mermaid
xychart-beta
    title "benchopt/benchmark_tsfm 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 16 --> 21
    line [17, 20, 20]
```

2026-12-09 17 → 2026-12-11 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `86fb40c5d522` · [字段定义](../../DATASET.md)*
