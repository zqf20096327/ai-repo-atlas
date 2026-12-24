# pyg-team/pyg-lib

⭐ 244 · C++ · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/pyg-team/pyg-lib) · [官网](https://pyg-lib.readthedocs.io) · 组织维护

**PyG 的底层图神经网络算子库，供 PyTorch 用户构建 GNN**

pyg-lib 是 PyG（PyTorch Geometric）体系的底层图神经网络算子库，为 PyTorch 用户提供低层的 GNN 计算实现。分发方式覆盖主要 OS/PyTorch/CUDA 组合的预构建 wheel，采用 CPython stable ABI（abi3），CI 用 abi3audit 校验并测试 CPython 3.11–3.15；另提供 Linux nightly wheel 与从源码编译安装的途径（需 ninja）。作为 pyg-team 维护的组件，它是 PyG 生态的底层依赖之一。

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

- 提供覆盖主要 OS/PyTorch/CUDA 组合的预构建 wheel
- 使用 CPython stable ABI，CI 以 abi3audit --strict 校验
- 支持 Linux nightly wheel 与源码编译两种额外安装途径

## 适用场景

- 在 PyTorch 中运行依赖 PyG 底层算子的图神经网络模型
- 为特定 PyTorch/CUDA 组合安装对应版本的 GNN 算子库
- 作为 PyG 生态的底层依赖参与 GNN 项目构建

## 场景标签

 · 领域:深度学习/图神经网络

## 证据(README 行号)

> L10: We provide pre-built Python wheels for all major OS/PyTorch/CUDA
> L19: pip install pyg-lib -f https://data.pyg.org/whl/torch-${TORCH}+${CUDA}.html

## 星数曲线

```mermaid
xychart-beta
    title "pyg-team/pyg-lib 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 242 --> 245
    line [243, 244, 244]
```

2026-11-25 243 → 2026-12-24 244（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `445b431d72ee` · [字段定义](../../DATASET.md)*
