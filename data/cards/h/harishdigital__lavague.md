# harishdigital/lavague

⭐ 434 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/harishdigital/lavague) · [官网](https://harishdigital.github.io/lavague/) · 组织维护

**面向开发者的浏览器自然语言 Agent 自动化框架**

Lavague 是一个开源框架，供开发者构建能在浏览器中导航并完成任务的 web agent。用户以自然语言编写 YAML 任务定义，可选择 OpenAI 或本地模型后端，通过 lavague init 生成项目脚手架；支持 headed/headless 两种运行模式，记录动作日志与 DOM 快照用于调试，HTML 报告可集成到 CI 做回归检查。README 以 Windows 10/11 参考页形式给出安装指引，MIT 许可，由贡献者维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言驱动的浏览器自动化任务，任务以 YAML 定义
- 支持 OpenAI 或本地模型后端
- 提供动作日志、DOM 快照与 HTML 报告用于调试与 CI 回归
- headless 模式与 --task 单任务重跑支持

## 适用场景

- 自动填写内部表单和旧系统门户数据抓取
- 对面向客户的 Web 应用跑夜间回归检查
- 用自然语言指令维护浏览器自动化流程

## 场景标签

`浏览器自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L1: Lavague - Browser Automation Agent Framework on Windows 10/11
> L35: The user begins with `lavague init`, picks the OpenAI or local model backend, and writes a first task in the YAML f
> L19: A QA automation lead at a mid-size insurance software vendor, three years with Lavague. The user builds browser age

## 星数曲线

```mermaid
xychart-beta
    title "harishdigital/lavague 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 5 --> 473
    line [44, 177, 257, 371, 434, 434]
```

2026-12-24 44 → 2026-12-29 434（+390）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `2493275d00af` · [字段定义](../../DATASET.md)*
