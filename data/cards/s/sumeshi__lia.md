# sumeshi/lia

⭐ 15 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/sumeshi/lia) · 个人维护

**给 DFIR 调查者的日志调查 AI Agent，可离线运行**

LIA 是一个调查日志文件并生成带原始记录引用报告的 AI Agent，支持完全离线的本地 LLM 运行。提供自动模式（按默认调查策略自主调查）与手动模式（通过 TUI 交互式下发指令）。内置日志发现与索引、记录搜索分组、调查状态持久化、Markdown 报告导出与证据 JSON。基于 Pi Coding Agent 驱动对话与工具调用，LIA Core 负责索引、检索、状态存储与引用校验，通过 Skills 与 parser.json 支持调查方法与日志格式定制。发布版为 Windows/Linux 的预打包 ZIP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动/手动两种调查模式，报告引用原始日志记录与保存的检索结果
- 支持本地 LLM 离线运行，模型通过 config/models.json 配置
- 案例目录持久化 Findings、假设、资产关系与追踪信息，可恢复调查
- Skills 与 regex/分隔符/键值解析器可自定义调查策略与日志格式

## 适用场景

- 对 Windows Security 等日志做事件溯源调查并生成可核查报告
- 离线环境下分析安全事件日志
- 对自定义格式的日志配置解析器后纳入调查
- 通过案例 Dashboard 浏览事件时间线与资产关联

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: LIA is an AI agent that investigates log files and produces reports with citations to the original records. It can r
> L133: The model chooses which logs to examine, tests explanations, and writes the report. Pi Coding Agent runs the conve

## 星数曲线

```mermaid
xychart-beta
    title "sumeshi/lia 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-21"]
    y-axis "stars" 12 --> 16
    line [13, 15, 15]
```

2026-12-16 13 → 2026-12-21 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `22a8aa496eac` · [字段定义](../../DATASET.md)*
