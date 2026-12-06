# VowpalWabbit/reinforcement_learning

⭐ 74 · C++ · MIT · 推送 2026-11-24 · [GitHub](https://github.com/VowpalWabbit/reinforcement_learning) · 组织维护

**强化学习交互侧 C++ 集成库：Predict/Log/Learn/Update**

Vowpal Wabbit 生态下的强化学习客户端库，提供 RL 循环交互侧的集成接口（Predict、Log、Learn、Update），以 C++14 编写并提供可选的 Python 绑定（pybind11，支持 Python 3.6+ 及 manylinux wheel）。源码经 git clone 获取，使用 vcpkg + CMake Presets 构建，Ubuntu/macOS/Windows 均有系统级依赖与构建说明（boost、cpprestsdk、flatbuffers、openssl、zlib 等），NuGet 打包可选开启。面向需要在其应用中接入 VW 强化学习回路的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 RL 循环交互侧接口：Predict、Log、Learn、Update
- 可选 Python 绑定（pybind11），提供 manylinux_2_28 wheel
- vcpkg + CMake Presets 构建，Linux/macOS/Windows 三平台构建说明
- 原生 NuGet 构建可打包依赖（RL_BUILD_NUGET=ON）

## 适用场景

- 在 C++ 应用中接入 Vowpal Wabbit 的强化学习学习回路
- 为 RL 决策服务记录交互日志并回传更新
- 通过 Python 绑定在 Python 项目中调用该库

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L6: # RL Client Library
> L7: Interaction-side integration library for Reinforcement Learning loops: Predict, Log, [Learn,] Update
> L16: ### Building with Vcpkg + CMake Presets

## 星数曲线

```mermaid
xychart-beta
    title "VowpalWabbit/reinforcement_learning 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 72 --> 75
    line [73, 74, 74]
```

2026-11-06 73 → 2026-12-06 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3194b5778d5f` · [字段定义](../../DATASET.md)*
