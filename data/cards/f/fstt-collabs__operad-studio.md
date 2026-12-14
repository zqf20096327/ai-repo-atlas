# fstt-collabs/operad-studio

⭐ 4 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/fstt-collabs/operad-studio) · 组织维护

**本地可视化画布：为个人构建和运行数据与机器学习流水线**

Operad Studio 是运行在本地的桌面式应用，通过浏览器连接本地服务器，在可视化画布上连接积木块完成数据加载与预处理、模型训练与比较、预测/指标/图表查看。支持 CSV、JSON、Excel 文件与图像文本数据，训练 scikit-learn 和 PyTorch 模型并复用产物；提供逐块进度与日志、流水线快照重跑、项目 ZIP 与 JSON 导出导入。通过 `operad mcp` 以 stdio 方式向 MCP 客户端暴露工具，默认只读，可加 `--allow-write` 与 `--allow-destructive` 授权。采用 AGPL-3.0 许可，当前为 0.0.0-dev 开发者预览版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可视化画布上连接数据块与模型块并运行流水线
- 训练 scikit-learn 与 PyTorch 模型，复用拟合产物
- 通过 MCP（stdio）接入 Agent，默认只读可分级授权写/删除
- 项目 ZIP 与流水线 JSON 的导出导入及版本评审机制

## 适用场景

- 在本地画布上搭建数据清洗到模型训练的完整流程
- 比较多个模型并查看预测结果、指标与图表
- 让 MCP 客户端中的 Agent 查找数据列或代为编辑流水线

## 场景标签

`模型训练` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3: Operad Studio is a local app for building data and machine learning pipelines on a visual canvas. Connect blocks to 
> L6: - Train scikit-learn and PyTorch models and reuse fitted models and other artifacts in later pipelines.

## 星数曲线

```mermaid
xychart-beta
    title "fstt-collabs/operad-studio 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-14"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-12 4 → 2026-12-14 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0e64dec737fd` · [字段定义](../../DATASET.md)*
