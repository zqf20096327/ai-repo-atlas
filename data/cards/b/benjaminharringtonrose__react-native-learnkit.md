# benjaminharringtonrose/react-native-learnkit

⭐ 3 · C++ · MIT · 推送 2026-12-20 · [GitHub](https://github.com/benjaminharringtonrose/react-native-learnkit) · [官网](https://benjaminharringtonrose.github.io/react-native-learnkit/) · 个人维护

**让 React Native 应用在设备上运行 scikit-learn 模型推理**

一个 React Native 库，通过纯 C++ JSI TurboModule 在 iOS/Android 设备上运行经 scikit-learn 训练并导出的模型与流水线：支持 196 个估计器及 XGBoost、LightGBM、CatBoost，预处理、文本向量化、嵌套集成随模型一并运行，输出与 Python 逐位一致（CI 对照 scikit-learn 1.6–1.10 校验）。模型以 JSON 或 .lkb 文件随应用分发，异步方法运行于原生线程池。要求 React Native 0.88+ New Architecture；Expo 需 development build。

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

- 支持 scikit-learn 1.10 中 196/209 个估计器，另含 XGBoost/LightGBM/CatBoost
- 纯 C++ JSI TurboModule，方法在原生线程池异步执行，不阻塞 JS 线程
- 模型文件为纯 JSON 或 .lkb 二进制，无 ONNX Runtime、无 pickle 依赖
- CI 中与 scikit-learn 1.6–1.10 逐位对齐校验，并提供设备端 selfTest()

## 适用场景

- 在移动应用中离线运行分类/回归模型预测
- 将训练好的 sklearn 流水线（含预处理与向量化）随 app 分发
- 在 Reanimated 手势或 VisionCamera 帧处理回调中调用模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: react-native-learnkit: run scikit-learn models in React Native. pipeline.fit(), then model.lk.json, then predictProb
> L7: that can work on new data is supported: 196 of the 209 in scikit-learn 1.10,
> L10: - **React Native first.** A pure C++ TurboModule over JSI, for the New

## 星数曲线

```mermaid
xychart-beta
    title "benjaminharringtonrose/react-native-learnkit 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9dc58c680619` · [字段定义](../../DATASET.md)*
