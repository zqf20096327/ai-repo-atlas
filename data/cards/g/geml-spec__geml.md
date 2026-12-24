# geml-spec/geml

⭐ 31 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/geml-spec/geml) · [官网](https://geml-spec.github.io/) · 个人维护 · 中文 README

**面向人机协作的块级可寻址轻量标记语言与 CLI**

GEML 定义了一种带统一可寻址块和标准动词的轻量文本格式，并配套 npm 全局安装的 CLI（geml list/get/set/replace/history）。核心机制：每个块有 #id，读写只作用于目标块而非整文，降低 LLM 上下文消耗；提供 build 时校验、=== embed 动态引用和 .gemlhistory 块级回滚。可直接对现有 Markdown 操作而不转换文件，也可经 --to md 投影为交付产物。代码 MIT、规范 CC BY 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- #id 块级寻址：get/set 只读写单个语义完整块
- .gemlhistory 提供单块原子回滚
- build 时校验引用与语法，错误写入被拦截
- geml list/get/find 可直接操作现有 Markdown，无需转换

## 适用场景

- 让 agent 高频编辑工程文档而不用整文重写
- 多人多 agent 共享文档时避免副本漂移
- 为 LLM 上下文预算做精细化的文档读写

## 场景标签

 · 领域:开发者工具/文档格式

## 证据(README 行号)

> L10: GEML is **a lightweight markup language with uniform, addressable blocks and standard verbs**.
> L23: npm i -g @geml/geml                             # Node 22+; puts geml on PATH
> L62: 1. **Context load and token bloat**: JSON/XML carry heavy wrapper syntax, and Markdown lacks structural metadata an

## 星数曲线

```mermaid
xychart-beta
    title "geml-spec/geml 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-25 31 → 2026-12-24 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6e360b681afb` · [字段定义](../../DATASET.md)*
