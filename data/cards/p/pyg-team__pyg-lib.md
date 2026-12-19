# pyg-team/pyg-lib

⭐ 244 · C++ · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/pyg-team/pyg-lib) · [官网](https://pyg-lib.readthedocs.io) · 组织维护

**为 PyG 提供底层图神经网络算子的 C++/CUDA 库**

pyg-lib 是 PyG（PyTorch Geometric）团队维护的底层图神经网络算子库，以 C++/CUDA 实现图学习中的核心低层操作，供 PyG 生态调用。提供覆盖 Linux/Windows/macOS、多版本 PyTorch 与 CUDA 组合的预编译 wheel（基于 CPython stable ABI，支持 3.11–3.15），亦支持 nightly 版与从源码安装。面向图神经网络开发者与科研用户，是依赖 PyTorch 运行的底层组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供多 OS/PyTorch/CUDA 组合的预编译 wheel
- wheel 使用 CPython stable ABI，支持 CPython 3.11–3.15
- CI 用 abi3audit --strict 检查 wheel 并逐版本测试
- 支持 nightly wheel 与源码安装路径

## 适用场景

- 为基于 PyG 的图神经网络模型提供底层算子
- 在指定 PyTorch/CUDA 版本组合下安装匹配的 wheel
- 从源码构建参与库的开发与贡献

## 场景标签

 · 领域:深度学习/图神经网络

## 证据(README 行号)

> L1: # pyg-lib
> L10: We provide pre-built Python wheels for all major OS/PyTorch/CUDA

## 星数曲线

```mermaid
xychart-beta
    title "pyg-team/pyg-lib 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-19"]
    y-axis "stars" 242 --> 245
    line [243, 244, 244]
```

2026-11-20 243 → 2026-12-19 244（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2dbed73d58fd` · [字段定义](../../DATASET.md)*
