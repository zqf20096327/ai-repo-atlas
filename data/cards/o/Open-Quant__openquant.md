# Open-Quant/openquant

⭐ 57 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Open-Quant/openquant) · [官网](https://open-quant.github.io/openquant/) · 组织维护

**金融机器学习方法 AFML 的 Rust 实现，带 Python 绑定**

OpenQuant 用 Rust 实现《Advances in Financial Machine Learning》书中的方法，并通过 maturin 构建 Python 扩展（分发名 pyopenquant，导入名 openquant），核心覆盖该书大部分章节并在 CI 中测试。项目处于 pre-release 阶段（0.1.0，未发布），需从源码构建；README 明确说明其基准是测量结果而非投资收益声明，实验性 runner 不是交易服务，相关工作通过 issues 跟踪并配有设计文档。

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

- Rust 实现覆盖 AFML 大部分章节并带 Python 绑定
- 提供按章节组织的模块索引与研究工作流（notebooks、可复现实验）
- 含 SADF 等核心测试与基准测试基础设施
- 提供面向 agent 的源码地图与验证命令指南

## 适用场景

- 在 Python 中调用 AFML 方法的 Rust 实现
- 复现和验证金融机器学习研究实验
- 参与金融 ML 工程化实践的开源协作

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5:  Rust implementations of the methods in Advances in Financial Machine Learning , with Python bindings.
> L18: Pre-release (0.1.0, unpublished). The Rust core covers most AFML chapters and is

## 星数曲线

```mermaid
xychart-beta
    title "Open-Quant/openquant 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-27", "2026-12-01"]
    y-axis "stars" 51 --> 58
    line [52, 53, 52, 56, 57, 57]
```

2026-10-29 52 → 2026-12-01 57（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `47dcba13cfec` · [字段定义](../../DATASET.md)*
