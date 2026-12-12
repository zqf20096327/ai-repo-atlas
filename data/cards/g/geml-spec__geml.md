# geml-spec/geml

⭐ 31 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/geml-spec/geml) · [官网](https://geml-spec.github.io/) · 个人维护 · 中文 README

**为 agent 提供块级可寻址读写的轻量标记语言与 CLI**

GEML 是一种轻量标记语言规范及配套 CLI：文档解析为带 #id 的类型化块树，通过 list/get/set/add/delete 等标准动词按块读写，写入为字节级拼接并整文档校验；配合 .gemlhistory 提供块级回滚。对已有 Markdown 可直接寻址而无需转换，也可用 .geml 作为编辑源，经 --to md|html 投影为交付产物。面向 agent 驱动的开发与知识工作场景，目标是降低长文档的上下文开销与多轮改写漂移。代码 MIT、规范 CC BY 4.0 许可。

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

- 每个块带 #id，get/set 按块读写，未读取内容不进入上下文
- list/get/set 等动词可直接作用于现有 Markdown 文件，不做转换
- .gemlhistory 提供单块原子回滚
- === embed 投影与构建期引用校验

## 适用场景

- 让 agent 只读改文档中的某一段而不是整个文件
- 多 agent 协作时以单一来源替代复制粘贴的漂移副本
- 把 .geml 编辑源投影为 .md/.html 发布

## 场景标签

 · 领域:LLM 基础设施/文档格式

## 证据(README 行号)

> L10: GEML is **a lightweight markup language with uniform, addressable blocks and standard verbs**.
> L20: **You can start without changing a thing.** `geml list`, `geml find` and `geml get` address the Markdown you alread
> L23: npm i -g @geml/geml                             # Node 22+; puts geml on PATH

## 星数曲线

```mermaid
xychart-beta
    title "geml-spec/geml 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-13 31 → 2026-12-12 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b0b1d2dd42e5` · [字段定义](../../DATASET.md)*
