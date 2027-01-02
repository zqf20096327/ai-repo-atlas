# shenyangs/Guanlan

⭐ 54 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shenyangs/Guanlan) · [官网](https://Guanlan.xin) · 个人维护 · 中文 README

**给 AI Agent 的中文互联网检索、阅读与信源路由 CLI**

观澜是面向 AI Agent 的中文互联网研究 CLI 工具，提供中文网页搜索与去重排序、按问题类型的信源路由（政策查官方与央媒、技术查开发者与 RSS）、网页转 Markdown 阅读、热榜与 RSS 观察、股票财经结构化入口，以及可追溯的证据包输出（evidence_bundle_v1、Archive 快照、Research Case 持久化任务、watch 长期意图雷达）。基础搜索无需 API 密钥或注册；当前处于 Alpha 阶段，部分平台能力依赖公开页面与显式授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 信源路由：政策、口碑、技术、产业分别匹配官方/社区/RSS/垂类媒体
- 证据包输出：evidence_bundle_v1 与 Archive 不可变快照、段落偏移可回查
- Research Case 支持长任务持久化、暂停、恢复与审计
- 基础包内置 3,099 条实操资料与专业文章索引，离线可检索

## 适用场景

- 让 Agent 检索中文政策原文并核对出处
- 让 Agent 观察中文互联网热榜与 RSS 动态
- 核对 GitHub 项目两次发布说明的差异
- 监控价格、日期、版本等页面信息变化

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L5:  临流观势，循源取义。观澜是面向 AI Agent 的中文互联网研究工具：会路由信源、阅读网页、观察热榜、整理证据。
> L29: 观澜不是“又一个搜索 CLI”，而是给 AI Agent 用的中文互联网研究底座：它会先判断该去哪里找，再把网页、热榜、RSS、官方源、垂类媒体和社区样本整理成可追溯的证据上下文。
> L47: 6. **证据包输出**：`research`、`yinshen`、`compare`、`timeline`、`dossier`、`recipe`、`archive`、`--format context` 面向 Agent 继续推

## 星数曲线

```mermaid
xychart-beta
    title "shenyangs/Guanlan 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-27", "2027-01-02"]
    y-axis "stars" 52 --> 58
    line [57, 53, 54, 54]
```

2026-12-03 57 → 2027-01-02 54（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `62fc4e13cf90` · [字段定义](../../DATASET.md)*
