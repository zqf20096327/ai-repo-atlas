# nika-open/nika

⭐ 103 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/nika-open/nika) · [官网](https://nika.sh) · 组织维护

**把重复 AI 工作固化成可检查、可运行、可溯源的工作流文件**

Nika 将用自然语言描述的重复性 AI 任务编译为 `.nika` 工作流文件。核心机制分四步：nika compile 生成文件、nika check 在不调用模型的情况下静态审计行为、触及的数据与成本上限、nika run 按选定模型执行、trace verify 校验哈希链运行记录。内置 lethal trifecta 拦截（需人工放行）、预算上限与人审门。提供 Rust 单二进制 CLI/TUI 与 TypeScript SDK，AGPL-3.0 开源，本地优先。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行前静态检查：不调模型即报告行为、权限与成本上限
- lethal trifecta（私读+不可信入+外发）拦截并要求人工放行
- 每次运行生成哈希链记录，单字节改动可定位断链处
- 支持本地与 API 模型，nika catalog 列出可用引擎

## 适用场景

- 把每周例会纪要提炼动作项这类重复任务固化成可复用文件
- 在生产流水线中要求部署步骤经人工确认后才执行
- 用本地模型运行包含敏感数据的工作流且不留外发

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: Nika turns repeatable AI work into a small file you keep. Say what you
> L74: Before anything runs, `nika check` reads the file and reports what it
> L35: tamper-evident record you can verify. One Rust binary with a terminal

## 星数曲线

```mermaid
xychart-beta
    title "nika-open/nika 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-05", "2026-12-12"]
    y-axis "stars" 99 --> 104
    line [100, 101, 103, 103]
```

2026-11-21 100 → 2026-12-12 103（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8a9e9ae84e5c` · [字段定义](../../DATASET.md)*
