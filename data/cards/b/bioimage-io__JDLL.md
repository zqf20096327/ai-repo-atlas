# bioimage-io/JDLL

⭐ 37 · Java · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/bioimage-io/JDLL) · [官网](https://github.com/bioimage-io/JDLL/wiki) · 组织维护

**Java 库：跨 DL 框架运行模型，供 Java 软件与脚本调用**

面向 Java 生态的深度学习模型运行库：以统一接口加载模型、创建张量并执行推理，屏蔽 PyTorch、Tensorflow、Onnx 等引擎的差异，可在同一会话使用多个框架，并从 Bioimage.io 仓库下载模型。库本体安装时不带引擎，按需安装各框架版本；引擎对 OS、Java 版本有兼容限制。目标用户起初是应用开发者，也支持有基础 Python 背景的生物图像分析师用 Jython 脚本调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 Java 接口运行 PyTorch/Tensorflow/Onnx 模型
- 同一会话管理多个 DL 框架引擎
- 与 Bioimage.io 模型仓库集成，可按模型名自动安装所需引擎
- 支持 Jython 脚本化使用

## 适用场景

- 在 Java 应用中集成深度学习模型推理
- 用 Jython 脚本运行 Bioimage.io 模型处理图像
- 按需安装和管理多种 DL 引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: This project provides a Java library for running Deep Learning (DL) models agnostically, enabling communication betw
> L10: JDLL is able to load models and make inference, create tensors, download Bioimage.io models and manage the supporte

## 星数曲线

```mermaid
xychart-beta
    title "bioimage-io/JDLL 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-13 37 → 2026-12-12 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f40baa724d22` · [字段定义](../../DATASET.md)*
