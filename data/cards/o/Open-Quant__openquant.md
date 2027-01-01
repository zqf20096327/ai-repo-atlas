# Open-Quant/openquant

⭐ 59 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Open-Quant/openquant) · [官网](https://open-quant.github.io/openquant/) · 个人维护

**金融机器学习方法 AFML 的 Rust 实现，带 Python 绑定**

OpenQuant 以 Rust 实现《Advances in Financial Machine Learning》书中的方法，覆盖书内大部分章节，并经 maturin 提供 Python 扩展（发行名 pyopenquant，导入名 openquant）。面向金融机器学习研究者与工程师，提供模块索引、研究工作流（notebooks 与可复现实验）、基准测试与 Agent 指南。项目处于 0.1.0 预发布阶段，未发布到 PyPI，需从源码构建，且明确声明实验性 runner 不构成交易服务或盈利策略证据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 实现 AFML 大部分章节方法，附 Python 绑定
- 按 AFML 章节组织的模块索引与研究工作流（notebooks、可复现实验）
- 内置测试与基准测试流程（cargo test，SADF 测试独立 nightly 门禁）

## 适用场景

- 在 Python/Rust 中复现与验证 AFML 书中的金融机器学习方法
- 为量化研究流程搭建可复现的实验与基准
- 在 CI 中运行金融 ML 方法的测试

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5:  Rust implementations of the methods in Advances in Financial Machine Learning , with Python bindings.
> L18: Pre-release (0.1.0, unpublished). The Rust core covers most AFML chapters and is

## 星数曲线

```mermaid
xychart-beta
    title "Open-Quant/openquant 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-18", "2026-12-25", "2027-01-01"]
    y-axis "stars" 56 --> 60
    line [57, 58, 59, 59]
```

2026-12-02 57 → 2027-01-01 59（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `47e6d076b1ed` · [字段定义](../../DATASET.md)*
