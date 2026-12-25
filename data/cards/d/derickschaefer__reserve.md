# derickschaefer/reserve

⭐ 12 · Go · NOASSERTION · 推送 2026-10-08 · [GitHub](https://github.com/derickschaefer/reserve) · [官网](https://reservecli.dev) · 个人维护

**访问 FRED 经济数据的跨平台 CLI，输出可接入 LLM 流水线**

用 Go 编写的命令行工具，用于检索、缓存和分析美联储圣路易斯分行 FRED API 的经济时间序列。采用 noun-verb 命令模型与 Unix 管道语义（stdin/stdout JSONL），内置 bbolt 嵌入式数据库实现本地持久化，无需外部数据库服务；提供 transform/window/analyze/chart 等管道算子、令牌桶限速与指数退避重试。单二进制零依赖，支持 Linux x86-64、Windows、ARM 与 Apple Silicon。README 标注 AI Ready：onboard 命令为 agent 与 LLM 输出机器可读文档，JSONL 输出可接入 LLM 工具链。使用需注册免费 FRED API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态二进制，跨平台原生运行，无外部运行时依赖
- 嵌入式 bbolt 数据库本地持久化，无需 Postgres/SQL Server
- JSONL stdin/stdout 管道语义，支持 CSV 输出
- onboard 命令为 agent/LLM/高级用户输出机器可读文档

## 适用场景

- 检索并本地缓存 FRED 经济时间序列做离线分析
- 把 GDP、失业率等数据以 JSONL 接入 LLM/agent 分析流水线
- 用管道算子做环比、滚动统计、趋势与图表等时间序列变换
- 在 cron 与自动化数据流水线中定时获取经济数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L21:  AI Ready
> L59: - **LLM and agentic workflow ready.** JSONL is the native input format for modern AI pipelines. Pipe `reserve` outp
> L192: `onboard` is different: it is a support/meta command that emits machine-readable documentation for agents, LLMs, a

## 星数曲线

```mermaid
xychart-beta
    title "derickschaefer/reserve 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-21 11 → 2026-12-25 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `257d03c6fd5d` · [字段定义](../../DATASET.md)*
