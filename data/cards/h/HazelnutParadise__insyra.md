# HazelnutParadise/insyra

⭐ 58 · Go · MIT · 推送 2026-11-29 · [GitHub](https://github.com/HazelnutParadise/insyra) · [官网](https://insyra.hazelnut-paradise.com) · 个人维护 · 中文 README

**Go 语言数据分析库：DataFrame、统计、ML 与 GPU 加速**

面向 Go 开发者的数据分析生态库，覆盖数据加载清洗、统计、可视化、机器学习与深度学习：ml 包提供回归、决策树、随机森林、梯度提升与交叉验证等 scikit-learn 风格建模；nn 包可加载运行 ONNX 模型（MobileNetV2、MiniLM 等）并在 Go 内训练，权重经 SafeTensors 与 PyTorch 互通；GPU 矩阵运算走 Metal/Vulkan/DirectX 12 的纯 Go WebGPU 后端，无设备时回退 CPU。内置 Python 双向变量共享与带 REPL 的 CLI，另提供容器镜像与 agent skills。实验性功能可能不稳定（README 自述）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Go 实现的 scikit-learn 风格 ml 包，模型可导出 ONNX
- nn 包加载并运行 ONNX 模型，含 autodiff 与 Sequential 训练 API
- GPU 通过 Metal/Vulkan/DirectX 12 的 WebGPU 后端加速，CPU 回退结果一致
- Python 双向变量共享与带 REPL/.isr 脚本的 CLI

## 适用场景

- 在 Go 项目中做数据处理、统计与可视化
- 不依赖 Python 运行时训练和导出机器学习模型
- 通过 CLI REPL 做交互式数据分析
- 接入 Fugle 行情数据做股票/期货分析回测

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L13: **Insyra** is a complete data analysis ecosystem for Go, spanning data loading and cleaning, statistics, visualizat
> L48: - **`ml`** gives you scikit-learn-style modeling: regressions (linear, ridge, lasso, logistic), decision trees, ran

## 星数曲线

```mermaid
xychart-beta
    title "HazelnutParadise/insyra 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-08", "2026-12-02"]
    y-axis "stars" 56 --> 60
    line [57, 58, 59, 58, 58]
```

2026-10-28 57 → 2026-12-02 58（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `47d7630c82d4` · [字段定义](../../DATASET.md)*
