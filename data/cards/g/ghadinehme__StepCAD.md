# ghadinehme/StepCAD

⭐ 31 · Python · 推送 2026-12-04 · [GitHub](https://github.com/ghadinehme/StepCAD) · [官网](https://ghadinehme.com/stepcad.github.io/) · 组织维护

**从 3D 网格恢复可执行可编辑 CadQuery 程序的模型仓库**

MIT 团队发布的 NeurIPS 2026 论文官方代码库，将 3D 网格转换为可执行、可编辑的 CadQuery CAD 程序。由两部分组成：基于 Qwen2.5-Coder-1.5B 的状态条件策略逐步生成程序操作（用 Point-MAE 编码目标与中间几何），以及几何引导的束搜索（每次操作尝试四种局部编辑，按与输入网格的 IoU 保留候选）。配套发布 ARCADE 数据集（354 万条可执行 CadQuery 程序），权重托管在 Hugging Face，首次运行时下载。提供 infer.py 推理脚本，输入 STL 网格输出程序。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐步状态条件生成：每步操作以目标点云、当前形状和已写操作为条件
- 程序空间搜索：参数精修（贝叶斯优化）、草图替换、补切、跳过操作四种局部编辑
- ARCADE 数据集含 354 万条可执行 CadQuery 程序与 3480 万中间状态
- 算子集覆盖拉伸、旋转、扫掠、放样、布尔、抽壳、圆角、倒角、阵列等

## 适用场景

- 把 STL 网格转换成可编辑的 CadQuery CAD 程序
- 训练或微调 mesh-to-CAD 生成策略
- 在 CADBench 上复现或对比 mesh-to-CAD 方法

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L10: **StepCAD** recovers executable, editable CAD programs (CadQuery) from 3D meshes. Existing learning-based methods t
> L14: 1. **Π-StepCAD, a state-conditioned CAD policy.** A Qwen2.5-Coder-1.5B policy writes the program *one operation at 
> L21: To train the policy, we introduce **ARCADE**, a dataset of 3.5M executable CAD programs with diverse operations and

## 星数曲线

```mermaid
xychart-beta
    title "ghadinehme/StepCAD 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 22 --> 32
    line [23, 24, 27, 28, 29, 30, 31, 31]
```

2026-12-05 23 → 2027-01-02 31（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `76695bdb1aa9` · [字段定义](../../DATASET.md)*
