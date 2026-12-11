# fsdatalab/quail

⭐ 247 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/fsdatalab/quail) · [官网](https://fsdatalab.github.io/quail) · 组织维护

**在 SQL 中运行 AI 函数的开源推理引擎**

Quail 是 Apache DataFusion 扩展，让 SQL 直接调用 AI 函数：AI.IF 在过滤/连接中按模型回答保留行，AI.SCORE 打分、AI.CLASSIFY 分类、AI.EXTRACT 抽取文本答案、AI.MAP 开放式生成。经 PyPI 安装（quail-engine），也提供 Rust crate 并可加入已有 DataFusion 会话；支持本地 CUDA GPU 与 Quail Server 远程 GPU（断连后查询继续运行）。来自 CMU Full Stack Data Lab，MIT 许可。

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

- 7 个 SQL AI 函数：IF/SCORE/CLASSIFY/EXTRACT/EXTRACT_SPAN/MAP/SAE_FEATURES
- 基于 Apache DataFusion 的解析、计划与执行
- Quail Server 支持远程 GPU 运行，客户端断连后查询继续
- 提供 Python 包与 Rust crate 两种接入方式

## 适用场景

- 用 SQL 过滤并标注大量评论文本
- 对非结构化文档批量抽取答案
- 在已有 DataFusion 会话中加入 AI 函数
- 把查询提交到远程 GPU 服务器执行

## 场景标签

`推理引擎` `数据分析` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L13: Quail runs SQL with AI functions. An AI function, such as
> L15: Quail is an Apache DataFusion extension:

## 星数曲线

```mermaid
xychart-beta
    title "fsdatalab/quail 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 181 --> 253
    line [187, 188, 190, 192, 193, 196, 197, 200, 201, 203, 211, 210, 211, 216, 218, 235, 247, 247]
```

2026-11-12 187 → 2026-12-11 247（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4adf51c5d1fa` · [字段定义](../../DATASET.md)*
