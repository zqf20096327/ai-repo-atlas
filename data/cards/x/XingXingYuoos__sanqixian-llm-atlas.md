# XingXingYuoos/sanqixian-llm-atlas

⭐ 4 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/XingXingYuoos/sanqixian-llm-atlas) · [官网](https://sanqixian.com) · 个人维护 · 中文 README

**LLM 架构核验知识库与显存/带宽测算 CLI 工具包**

收录 154 个经官方 config.json 与论文核验的模型架构记录（未公开属性显式存为 null），并提供零第三方依赖的纯 Python 引擎 sqx_atlas：支持 MHA/GQA/MLA KV-Cache 对比计算、多 GPU 显存测算、Decode HBM 带宽 roofline 估算与数据集完整性校验。面向大模型算法与工程实践者及面试准备者；代码 MIT 许可，数据与文档为 CC BY-NC-SA 4.0（非商业），另有 49 章研发史等编辑内容仅在线上平台提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 154 个模型架构记录经 config.json/论文核验，未公开属性显式置 null
- sqx_atlas CLI：136 模型多 GPU 显存测算与 decode 带宽 roofline 估算
- MHA/GQA/MQA/MLA/SSM KV-Cache 压缩对比计算
- JSON Schema + CI 自动校验数据集不变量

## 适用场景

- 部署前估算模型在不同精度/上下文/批量下的显存与带宽需求
- 对比不同注意力机制的 KV-Cache 体积
- 查阅模型架构参数的一手来源核验记录

## 场景标签

 · 领域:LLM 基础设施/知识库与工程测算工具

## 证据(README 行号)

> L5:  Config- and paper-verified LLM architecture dataset, KV-Cache compression math, and serving VRAM/bandwidth roofline
> L21: 2. **Executable Architecture Math**: Instead of a static link dump, the structured knowledge base directly powers a

## 星数曲线

```mermaid
xychart-beta
    title "XingXingYuoos/sanqixian-llm-atlas 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-17"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-04 4 → 2026-12-17 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `893380c4df99` · [字段定义](../../DATASET.md)*
