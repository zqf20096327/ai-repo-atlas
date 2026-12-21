# nanojudge/nanojudge

⭐ 30 · Rust · MIT · 推送 2026-11-30 · [GitHub](https://github.com/nanojudge/nanojudge) · [官网](https://nanojudge.ai/) · 个人维护

**用 LLM 作评审，按自定义标准给任意列表打分排序**

以 LLM 为评审的通用排序引擎：用户给出评判标准与任意长度的条目列表，工具将任务拆为大量两两对决的小 prompt，自适应选取相近强度条目对比，按 Bradley-Terry 统计合并胜负得到带 95% 置信区间的排名，并测量校正位置偏差。支持任意 OpenAI 兼容端点、多评审面板按权重分派、判定 JSONL 保存与复用、endpoint 首次使用前自动探测。Rust 编写，提供预编译二进制与 cargo 源码安装，core crate 无 IO 可作 Rust 库使用；另有托管版 nanojudge.ai。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bradley-Terry 统计合并两两对决结果，输出带置信区间的得分排名
- 自适应选择对决组合，自动测量并校正 LLM 位置偏差
- 多评审面板按权重分派判定，首次使用前自动探测端点
- 支持判定 JSONL 保存/加载与机器可读 JSON 输出

## 适用场景

- 按自定义标准（如哪个更健康）对任意长度的条目列表排名
- 作为嵌入/关键词检索之后的第二阶段重排
- agent 系统中让小模型在大量候选间做主观排序选择

## 场景标签

 · 领域:LLM 基础设施/排序与评测

## 证据(README 行号)

> L3: NanoJudge quantifies the relative strengths of arbitrary items under a criterion you define, using LLMs as judges. P
> L5: Instead of overwhelming an LLM with one massive prompt, NanoJudge breaks the task down into a large number of small 
> L7: Works with any OpenAI-compatible API endpoint.

## 星数曲线

```mermaid
xychart-beta
    title "nanojudge/nanojudge 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-22 30 → 2026-12-21 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `45dcfddac9f7` · [字段定义](../../DATASET.md)*
