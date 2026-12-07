# google/sedpack

⭐ 38 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/google/sedpack) · [官网](https://google.github.io/sedpack/) · 组织维护

**面向深度学习的可扩展数据打包库**

源自 SCAAML 项目重构的 Python 数据打包库，用于将数据集以分片（shard）形式高效存储与读取，支持 TensorFlow 可选依赖下的 tfrec 分片格式与 Dataset.as_tfdataset 读取接口。安装方式为 pip 安装或源码开发安装；源码模式需 python3-dev、gcc 与 Rust（maturin 构建 Rust 扩展）。附带 MNIST 教程与在线文档。内置 SKILL.md 形式的 AI 编码助手技能文档，可通过 library-skills、npx skills、Gemini CLI 三种方式接入 40+ 编码 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 tfrec 分片格式与 Dataset.as_tfdataset 读取接口（TensorFlow 为可选依赖）
- Rust 扩展（sedpack._sedpack_rs）用于核心实现
- 内置 SKILL.md 技能文档，支持 library-skills/npx skills/Gemini CLI 三种接入方式
- 提供 requirements.txt 哈希锁定的依赖管理流程

## 适用场景

- 为深度学习训练流水线打包和读取大规模数据集
- 以 tfrec 格式对接 TensorFlow 训练流程
- 让 AI 编码助手通过 SKILL.md 学习 sedpack API 用法

## 场景标签

 · 领域:机器学习基础设施/数据处理

## 证据(README 行号)

> L7: Mainly refactored from the SCAAML project.
> L94: ## AI Agents and LLM Skills
> L22: TensorFlow 2.x is an optional dependency

## 星数曲线

```mermaid
xychart-beta
    title "google/sedpack 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-06", "2026-12-07"]
    y-axis "stars" 37 --> 40
    line [38, 39, 38, 38]
```

2026-11-07 38 → 2026-12-07 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `8671b34ee8d7` · [字段定义](../../DATASET.md)*
