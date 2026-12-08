# pyg-team/pyg-lib

⭐ 244 · C++ · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/pyg-team/pyg-lib) · [官网](https://pyg-lib.readthedocs.io) · 组织维护

**PyTorch Geometric 的底层图神经网络算子库**

pyg-lib 是 PyG（PyTorch Geometric）生态的底层图神经网络算子库，为图神经网络计算提供低层运算支持。以 Python wheel 形式分发，覆盖 Linux/Windows/macOS 与多个 PyTorch/CUDA 组合，wheel 使用 CPython stable ABI（支持 3.11–3.15），CI 用 abi3audit 校验并提供 nightly wheel 与源码安装方式。README 未展开具体算子功能说明。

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

- 提供覆盖主流 OS/PyTorch/CUDA 组合的预编译 wheel
- 使用 CPython stable ABI，支持 CPython 3.11–3.15
- 提供 nightly wheel 与源码安装途径

## 适用场景

- 作为 PyG 依赖安装底层图神经网络算子
- 在多平台/多 CUDA 环境下部署 PyTorch 图学习栈

## 场景标签

 · 领域:深度学习/图神经网络

## 证据(README 行号)

> L10: We provide pre-built Python wheels for all major OS/PyTorch/CUDA
> L19: pip install pyg-lib -f https://data.pyg.org/whl/torch-${TORCH}+${CUDA}.html

## 星数曲线

```mermaid
xychart-beta
    title "pyg-team/pyg-lib 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-26", "2026-12-08"]
    y-axis "stars" 242 --> 245
    line [243, 244, 244]
```

2026-11-08 243 → 2026-12-08 244（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `63f94a7f6adf` · [字段定义](../../DATASET.md)*
