# Gloriagroup/prometheus-prompts

⭐ 440 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Gloriagroup/prometheus-prompts) · [官网](https://gloriagroup.github.io/prometheus-prompts/) · 组织维护

**面向后端工程师与提示词工程师的结构化提示词模板库**

一个带版本化管理的结构化提示词库，提供模板编辑、变量替换、可复用链（Chain Builder）、版本历史与回滚、JSON 导出导入以及批量运行等功能，文档以参考页形式发布于 GitHub Pages。README 通过一位物流创业公司后端工程师的访谈式叙述展示日常工作流：维护支持工单分类、SQL 起草与文档摘要类提示词，团队通过 JSON bundle 共享链配置。内容以使用体验为主，具体安装与运行方式未在可见部分给出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 版本化模板管理与 diff 对比、按 tag 回滚
- Chain Builder 多阶段链与变量命名
- JSON bundle 导出导入实现团队共享
- Batch Runner 批量验证链行为

## 适用场景

- 维护团队共用的工单分类与 SQL 起草提示词
- 搭建多阶段的文档摘要处理链
- 提示词改动后回滚到历史版本排查回归

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Prometheus Prompts - versioned templates, variable substitution, reusable chains, prompt library
> L19: A backend engineer at a small logistics startup who has used Prometheus Prompts for about four months. They maintai

## 星数曲线

```mermaid
xychart-beta
    title "Gloriagroup/prometheus-prompts 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 18 --> 478
    line [56, 190, 269, 380, 440, 440]
```

2026-12-24 56 → 2026-12-29 440（+384）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c667c5a70af0` · [字段定义](../../DATASET.md)*
