# HazelnutParadise/insyra

⭐ 58 · Go · MIT · 推送 2026-11-29 · [GitHub](https://github.com/HazelnutParadise/insyra) · [官网](https://insyra.hazelnut-paradise.com) · 组织维护 · 中文 README

**Go 的一体化数据分析库：DataFrame、统计、ML/DL 与 GPU 加速**

面向 Go 开发者的数据分析库，覆盖数据加载清洗、统计、可视化、机器学习与深度学习：ml 包提供回归、决策树、随机森林、交叉验证等 scikit-learn 风格建模，nn 包可加载/训练神经网络并导出 ONNX。纯 Go 实现，无 Python 运行时与 cgo，GPU 通过 WebGPU 后端（Metal/Vulkan/DirectX 12）加速，支持与 Python 双向变量共享，另附 CLI/REPL 与 AI agent 技能文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Go 的 ml 包：回归、树模型、梯度提升、交叉验证与网格搜索，导出 ONNX
- nn 包可加载 MobileNetV2、MiniLM 等 ONNX 模型并带 autodiff 训练 API
- GPU 通过 Metal/Vulkan/DirectX 12 的 WebGPU 后端运行，无设备时回退 CPU
- 附 CLI/REPL、`.isr` 脚本与面向 AI agent 的 skills

## 适用场景

- 在 Go 项目中直接做 DataFrame 操作与统计建模，不依赖 Python
- 在 Go 中加载/微调 ONNX 模型或用 SafeTensors 与 PyTorch 互转权重
- 通过 CLI/REPL 快速做回归等数据分析探索

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: **Insyra** is a complete data analysis ecosystem for Go, spanning data loading and cleaning, statistics, visualizat
> L48: - **`ml`** gives you scikit-learn-style modeling: regressions (linear, ridge, lasso, logistic), decision trees, ran

## 星数曲线

```mermaid
xychart-beta
    title "HazelnutParadise/insyra 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-10-29", "2026-10-31", "2026-11-08", "2026-11-30"]
    y-axis "stars" 56 --> 60
    line [57, 58, 59, 58, 58]
```

2026-10-26 57 → 2026-11-30 58（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `cb7852bc6921` · [字段定义](../../DATASET.md)*
