# lab-emi/OpenDPD

⭐ 186 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/lab-emi/OpenDPD) · [官网](https://www.tudemi.com) · 组织维护

**PyTorch 功放建模与数字预失真训练框架**

TU Delft EMI Lab 开发的 PyTorch 框架，用于功率放大器行为建模与数字预失真：覆盖信号生成/数据集构建、PA 行为模型训练、DPD 训练与导出预失真 I/Q 信号的四步流程。提供浏览器版与本地版 Studio 图形界面、Headless CLI 和 Python API 三种使用方式，共用同一训练核心；内置 DPD Arena 基准（固定 PA 模型下扫描 250–2,000 参数配置并比较 EVM/ACLR/复杂度）。README 强调经 PA 模型评估的 DPD 结果属仿真，需物理测量验证。欢迎贡献骨干网络、预训练模型与实测数据集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Studio（Web/本地）、CLI、Python API 三种入口共用同一训练核心
- 四步 PA→DPD 工作流：数据构建、PA 建模、DPD 训练、导出预失真 I/Q
- DPD Arena 基准：统一冻结 PA 模型下按 EVM/ACLR/复杂度 FoM 比较配置
- 支持导入用户自己的 I/Q 实测数据

## 适用场景

- 为射频功放训练行为模型并做数字预失真设计
- 在统一基准上比较不同 DPD 网络骨干的精度与复杂度
- 通过 Python API 或 CLI 批量自动化 PA/DPD 实验
- 复现论文中的 DPD 训练结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L19: OpenDPD is a PyTorch framework for power amplifier (PA) modeling and digital predistortion (DPD), developed by the 
> L57: PyTorch, Studio and pywebview install together; no Node.js is needed. uv selects a PyTorch backend for the detected
> L61: Studio 2.3 adds **DPD Arena** with Rank, Submit and Rules pages. The benchmark uses only **APA_200MHz_b**. Compare 

## 星数曲线

```mermaid
xychart-beta
    title "lab-emi/OpenDPD 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-06"]
    y-axis "stars" 180 --> 187
    line [181, 182, 183, 184, 185, 186, 186]
```

2026-11-06 181 → 2026-12-06 186（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `089a7b351de2` · [字段定义](../../DATASET.md)*
