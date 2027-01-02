# apogex/corbase

⭐ 19 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/apogex/corbase) · [官网](https://corbase.app) · 个人维护

**给 Apple Watch 用户的本地化健康/训练数据分析桌面应用**

读取 Apple Health 导出数据，在本地 DuckDB 数据库中存储并分析睡眠阶段、HRV、静息心率、训练负荷（TRIMP/CTL/ATL/TSB/ACWR）与跑步比赛预测等指标，提供 4 种仪表盘预设、滚动个人基线、每日日志与 AES-256-GCM 加密备份。数据不经外部服务器；可选 AI 分析师功能支持自备 API key（Gemini/OpenAI/Anthropic/OpenRouter/自定义 OpenAI 兼容服务）或通过 Ollama 离线运行本地模型。支持 macOS（Apple Silicon）与 Linux（x86_64）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 DuckDB 存储 Apple Health 数据，无账户、无遥测
- 恢复评分、每日 GO/CAUTION/NO-GO 门控与周期感知基线
- 可选 AI 分析师：云端 BYOK 或 Ollama 离线本地模型加 Local-Only Lock
- 训练负荷指标（Banister TRIMP、CTL/ATL/TSB、ACWR、Monotony/Strain）与跑步成绩预测

## 适用场景

- 在桌面端查看 Apple Watch 多年睡眠与 HRV 历史趋势
- 按周管理跑步训练负荷与比赛目标（5K 到超马）
- 通过 iCloud Drive 同步 iPhone 健康导出并加密备份
- 用本地 LLM 离线问答自己的健康数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L4:  Local-first recovery, sleep, readiness & endurance analytics for Apple Health.
> L20: - Built-in **Multi-Provider AI Analyst (Cloud BYOK & Local Ollama)** is completely optional: connect your own API k
> L24: - **Smart Dashboards, Quiet Precision UI & Refreshed Icon**: 4 built-in presets (`Health & Sleep`, `Active Fitness`

## 星数曲线

```mermaid
xychart-beta
    title "apogex/corbase 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 20
    line [5, 17, 19, 19]
```

2026-12-28 5 → 2027-01-02 19（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e23eaeb7033c` · [字段定义](../../DATASET.md)*
