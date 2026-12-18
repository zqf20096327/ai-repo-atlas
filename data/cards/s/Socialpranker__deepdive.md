# Socialpranker/deepdive

⭐ 252 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Socialpranker/deepdive) · [官网](https://socialpranker.github.io/deepdive/) · 个人维护 · 中文 README

**为 Claude Code 提供结构化深度研究流程的技能**

以 Claude Code 技能形式分发的研究流程（SKILL.md + references/）：把「研究某主题」组织为 13 个阶段，包括计划评审门、并行子代理搜索、claims 台账与多源三角验证、CRAG 式证据过滤、多角度红队与引用忠实性核验。每次运行产出可复用文件夹（plan.md、claims.csv、findings、报告与验证 JSON），并带校验脚本检查各阶段文件产物是否齐全。支持中/英/俄语请求，也提供手动加载到其他 LLM 的可移植用法。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 阶段流程含计划评审门与并行子代理搜索
- 引用忠实性核验输出 SUPPORTED/PARTIAL/UNSUPPORTED 判定
- 29 个命名搜索频道与 460+ 统计数据源目录
- validate_phases.py 以文件产物校验各阶段是否执行

## 适用场景

- 对某个技术选型问题做多源调查并留存过程文件
- 验证一个假设并要求每条论断可溯源到具体引文
- 生成进入决策流程的一页 memo 与决策走查记录

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: ### A structured meta-research skill for Claude Code
> L29: A Claude Code skill that turns **"research this topic"** into a ** 13 -phase pipeline** with hypothesis testing, pa

## 星数曲线

```mermaid
xychart-beta
    title "Socialpranker/deepdive 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-18"]
    y-axis "stars" 239 --> 385
    line [373, 259, 258, 257, 252, 251, 252, 251, 252, 253, 252, 252]
```

2026-11-19 373 → 2026-12-18 252（-121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5b93b0aab270` · [字段定义](../../DATASET.md)*
