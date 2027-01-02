# RoboConan/RoboConan

⭐ 13 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/RoboConan/RoboConan) · 组织维护

**面向边缘设备 CV/ML/机器人领域的 Conan 配方仓库**

从 ConanCenter fork 而来的纯配方（recipes-only）仓库，按设计不提供预编译二进制，依赖 Conan v2.2+ 使用。覆盖 CUDA/oneAPI 工具链、TensorRT、ONNX Runtime、PyTorch、llama.cpp、whisper.cpp、SLAM 与求解器等库的构建配方，全部支持交叉编译到 linux-aarch64；截至 2025-09 在上游基础上新增 440 个配方、8,000 次提交。用户需自行托管二进制仓库并按需启用可选组件。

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

- 语言与 Toolkit 级完整 CUDA 支持，含 Nvidia 全部二进制包
- llama.cpp 与 whisper.cpp 配方支持 CUDA 及全部后端
- 全部库经测试支持交叉编译到 linux-aarch64
- 440 个新增配方，与上游 ConanCenter 持续同步

## 适用场景

- 为边缘设备交叉编译 CV/ML/机器人依赖库
- 自托管带定制构建档的二进制仓库
- 获取 CUDA/oneAPI 相关包的最新构建配方

## 场景标签

 · 领域:软件开发/包管理与科学计算

## 证据(README 行号)

> L3: RoboConan is a recipes-only Conan repository, forked from ConanCenter to
> L4: deliver faster iteration, broader coverage (CV/ML/robotics, especially on
> L26: - llama.cpp and whisper.cpp with CUDA and all other backends supported.

## 星数曲线

```mermaid
xychart-beta
    title "RoboConan/RoboConan 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6ee7507e59b9` · [字段定义](../../DATASET.md)*
