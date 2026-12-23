# criticaldata/ShortKit-ML

⭐ 20 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/criticaldata/ShortKit-ML) · [官网](https://criticaldata.github.io/ShortKit-ML/) · 组织维护

**检测嵌入中捷径学习/敏感属性泄漏的本地审计工具包**

ShortKit-ML 是一个检测机器学习嵌入中捷径学习的 Python 工具包：输入任意模态编码器产生的嵌入矩阵、属性数组与任务标签数组，运行校准的条件探针检验（逻辑回归 + 置换零分布，p<0.05 判定），另附 5 个次要探测器和 19 个探索性检测器与 6 种缓解方法，结果输出为 HTML/PDF 报告。全部在本地运行，不上传数据；提供仪表盘界面与 MCP 服务器供 agent 调用，并有方法排行榜接受社区提交。论文复现依赖需 PhysioNet MIMIC-CXR 访问权限的受限数据集。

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

- 校准条件探针检验：out-of-fold AUROC 对置换零分布判定
- 支持任意编码器与模态，仅依赖嵌入矩阵输入
- 本地运行不上传数据，仪表盘绑定 127.0.0.1，MCP 走 stdio
- 统一基准排行榜支持提交新检测/缓解方法

## 适用场景

- 审计医学影像嵌入是否携带任务标签之外的患者属性
- 复现论文中捷径检测实验的表格与图表
- 通过 MCP 让 agent 对本地文件直接运行审计

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L16: - **Any embedding, any modality.** The package only sees a float matrix `(n_samples, embedding_dim)`, one attribute
> L18: - **One calibrated test.** A conditional probe (L2 logistic regression predicting the attribute from the embedding 

## 星数曲线

```mermaid
xychart-beta
    title "criticaldata/ShortKit-ML 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-22", "2026-12-23"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-24 19 → 2026-12-23 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f3520645ae0a` · [字段定义](../../DATASET.md)*
