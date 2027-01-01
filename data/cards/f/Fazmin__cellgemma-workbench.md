# Fazmin/cellgemma-workbench

⭐ 6 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/Fazmin/cellgemma-workbench) · 个人维护

**本地 GPU 桌面应用：预测人体细胞对药物与基因扰动的响应**

为 Google DeepMind 的 CellGemma 模型提供的 Windows 桌面工作台：用户描述药物（含 SMILES）、基因敲低或细胞因子，应用本地推理输出基因上调/下调排序与预测倍数变化。支持批量扰动筛选排序、两次预测对比（散点图/相关系数）、运行历史与 CSV/JSON 导出；运行记录存于本地 SQLite。内置 llama.cpp 引擎下载、模型校验转换与解码网络，无需云端账户。仅限科研用途，不可用于临床决策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 GPU 运行 CellGemma，数据不离开本机
- 支持批量扰动筛选并按目标基因排序
- 每次运行保存完整 prompt、设置与输出，可对比与导出
- 内置模型校验与 llama.cpp 精度对齐验证记录

## 适用场景

- 在自己电脑上预测药物处理后细胞基因表达的变化
- 对几十到上百个扰动做批量筛选并按关键基因排序
- 对比两组预测结果的差异基因与相关性
- 保留可检索、可导出的预测实验记录

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: on or off when a cell is treated. You describe a treatment, pick a cell, and the app shows the genes CellGemma
> L12: expects to go up or down, with predicted fold changes. Everything runs locally on your GPU: no cloud account,
> L95: 2. CellGemma, running in a local llama.cpp server, writes a ranked list of genes that move up or down

## 星数曲线

```mermaid
xychart-beta
    title "Fazmin/cellgemma-workbench 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-26", "2026-12-27", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-07 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `3f9b4361445d` · [字段定义](../../DATASET.md)*
