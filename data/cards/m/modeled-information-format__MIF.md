# modeled-information-format/MIF

⭐ 15 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/modeled-information-format/MIF) · [官网](https://mif-spec.dev/) · 组织维护

**面向 AI 知识互换的便携开放格式规范（JSON-LD+Markdown）**

MIF 是一个内容模型规范，为 OKF 开放知识格式定义具体的类型系统：semantic/episodic/procedural 三种基础知识类型、带类型的关系边、来源与信任层级、双时间轴有效性窗口。Markdown 为规范表示，JSON-LD 为派生投影，由 scripts/mif_convert.py 转换生成；规范站发布 llms.txt 系列。仓库含 schema/mif.schema.json 校验、okf_validate.py 一致性检查与 0.1→1.0 迁移脚本，MIT 许可。AI Memory 是其首个领域 profile。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown 规范表示 + JSON-LD 派生投影，经 mif_convert.py 再生成
- semantic/episodic/procedural 三类基础知识类型与带类型关系边
- 双时间轴有效性窗口与 W3C PROV 对齐的来源/信任层
- 每个 MIF bundle 同时是合规 OKF bundle，附 JSON Schema 校验

## 适用场景

- 为 AI agent 记忆定义可移植、带溯源的知识存储格式
- 在系统间无损往返交换 Markdown 概念文档与语义投影
- 给记忆条目补充来源、信任层级与新鲜度语义

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L14: **MIF is the opinionated, OKF-compliant content model that fills OKF's
> L19: provenance/trust, and validity/freshness semantics. **AI memory is the first
> L26: A MIF bundle is a directory tree of `.md` concept files — **a valid OKF

## 星数曲线

```mermaid
xychart-beta
    title "modeled-information-format/MIF 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-12", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2ac6e8384db0` · [字段定义](../../DATASET.md)*
