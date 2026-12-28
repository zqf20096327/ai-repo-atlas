# RealAlexandreAI/json-repair

⭐ 385 · Go · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/RealAlexandreAI/json-repair) · [官网](https://pkg.go.dev/github.com/RealAlexandreAI/json-repair) · 个人维护 · 中文 README

**Go 库与 CLI：修复 LLM 输出的异常 JSON**

json-repair 是一个 Go 库和命令行工具，用于修复 LLM 输出中的 JSON 异常，是 Python 项目 json_repair 的 Go 移植。自动检测并纠正单引号、未闭合括号、Python 字面量、全角标点、代码围栏等多种格式问题；支持 JSON Schema 引导的修复（standard/salvage 模式）、流式稳定部分 JSON、日志记录与严格模式。零第三方依赖，提供 go get 安装库、Homebrew 安装 CLI、Releases 下载二进制三种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RepairJSON/MustRepairJSON 紧凑修复与 RepairWithOptions 高级选项 API
- JSON Schema 引导修复，含 standard 与 salvage 模式
- StreamStable 流式部分 JSON 稳定输出
- CLI 可与命令管道串联，零第三方依赖

## 适用场景

- 解析 LLM 返回的带围栏、注释或格式错误的 JSON
- Agent 管道中对接收到的部分 JSON 做流式稳定解析
- 按 JSON Schema 修复并丢弃不合规的数组项

## 场景标签

 · 领域:LLM 基础设施/输出解析

## 证据(README 行号)

> L25: Welcome to json-repair, your go-to solution for fixing the JSON anomalies that can sidetrack your Large
> L26: Language Model (LLM) processes. It is a Go library and a small CLI, a Go port of

## 星数曲线

```mermaid
xychart-beta
    title "RealAlexandreAI/json-repair 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-28"]
    y-axis "stars" 382 --> 386
    line [383, 384, 385, 385]
```

2026-11-29 383 → 2026-12-28 385（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `90f9150534b6` · [字段定义](../../DATASET.md)*
