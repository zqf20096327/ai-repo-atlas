# github/spec-kit

⭐ 154,861 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/github/spec-kit) · [官网](https://github.github.com/spec-kit/) · 组织维护

**为 AI 编码代理提供结构化流程与模板的开发工具包**

开源工具包，为 AI 编码代理提供结构化流程、可复用模板与文档化产出。内置三条流程入口：规格驱动开发（SDD，含 constitution/specify/plan/tasks/implement/converge 命令链）、bug 修复扩展、想法评估扩展；另提供集成（连接/切换编码代理）、扩展、预设、工作流、目录（catalog）、认证等组合机制，支持自建流程与私有目录。通过 uv 安装 specify-cli，需 Python 3.11+，支持 Linux/macOS/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.4 天,年发版 100,312 位贡献者
- 涨星:近 1 天 **+164**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:WINDOWS / MACOS / LINUX · 协议:—

## 能力要点

- 三条独立流程入口：SDD、bug 修复、想法评估，按需安装扩展
- 可组合机制：集成、扩展、预设、工作流、overlay、bundle、catalog
- 命令搜索（extension/preset/workflow/bundle search）与私有目录、离线自托管目录
- 提供 specify CLI 与多语言文档（英/中/日/韩）

## 适用场景

- 用规格驱动流程从规范生成计划、任务与代码
- 对已有项目做结构化 bug 评估、修复与验证
- 用证据评估一个想法是否值得投入（go/clarify/kill）
- 为团队定制或自带开发流程并打包分享

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L15: Spec Kit is an open source toolkit that gives AI coding agents structured
> L38: |Connect to or switch between coding agents|Integration|
> L64: You need Python 3.11+, uv,

## 星数曲线

```mermaid
xychart-beta
    title "github/spec-kit 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 148993 --> 155394
    line [149526, 149678, 149786, 149918, 150101, 150274, 150484, 150680, 150813, 150927, 151028, 151166, 151372, 151566, 152253, 152667, 152897, 153166, 153427, 153632, 153816, 153962, 154155, 154402, 154861, 154861]
```

2026-11-12 149,526 → 2026-12-11 154,861（+5,335）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e47ba79847fe` · [字段定义](../../DATASET.md)*
