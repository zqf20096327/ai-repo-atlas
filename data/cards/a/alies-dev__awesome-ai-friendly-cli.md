# alies-dev/awesome-ai-friendly-cli

⭐ 10 · Makefile · CC0-1.0 · 推送 2026-04-25 · [GitHub](https://github.com/alies-dev/awesome-ai-friendly-cli) · 个人维护

**为 AI agent 收集各语言 CLI 静音旗标与配置的清单**

一个 awesome 类清单仓库，收录 Node.js、Python、Go、Rust 等十余个生态中常用 CLI 工具（如 npm、pytest、cargo、gradle）用于关闭进度条、颜色码、横幅与交互提示的旗标和环境变量，汇总为 --no-color、--quiet、--json、CI=true 等通用模式表。面向使用 AI agent 编写代码的开发者，用途是减少 CLI 输出对模型上下文窗口的 token 占用。仓库还列出 rtk 等 CLI 代理工具条目，接受社区贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 Node.js/Python/PHP/Go/Rust/Ruby/Java/Kotlin/Swift/.NET 十个生态的 CLI 旗标
- 汇总 --no-progress/--no-color/--json/NO_COLOR=1/CI=true 等通用静音模式
- 收录可在 agent 与 shell 之间压缩输出的 CLI 代理工具 rtk

## 适用场景

- 配置 CI 或 agent 环境时查找关闭 CLI 彩色与进度输出的旗标
- 减少 AI 编程助手上下文窗口中浪费的 CLI 输出 token
- 为多语言项目整理一套统一的机器可读输出配置

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # Awesome AI-Friendly CLI
> L5: AI agents don't need progress bars, color codes, banners, or interactive prompts. Most CLI tools have flags to turn 

## 星数曲线

```mermaid
xychart-beta
    title "alies-dev/awesome-ai-friendly-cli 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `29db95db3937` · [字段定义](../../DATASET.md)*
