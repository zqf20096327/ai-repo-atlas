# Kingler16/Velora

⭐ 52 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/Kingler16/Velora) · [官网](https://kingler16.github.io/Velora/) · 个人维护

**个人投资者的 AI 财富顾问：自动生成组合简报**

自托管的个人财富顾问工具：每周两次收集组合市场数据、宏观指标与新闻，通过 Claude Code CLI（--print 模式，使用已有 Max/Pro 订阅，不直接调 API）生成投资简报，展示在 FastAPI+HTMX 的暗色仪表盘上；可选 Telegram 机器人与自建 SwiftUI iOS 应用作为通知与交互通道。支持多账户多币种组合跟踪、税务亏损收割、买卖建议追踪与命中率统计，可部署在树莓派（约 90MB 内存）。README 声明仅供教育参考，非投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Claude Code CLI 使用订阅额度，无单独 API 费用
- 双周简报、月度报告与按需个股深度分析
- 多账户多币种组合跟踪与税务亏损收割
- Web/Telegram/iOS 多通道通知，setup wizard 引导配置

## 适用场景

- 每周自动收到组合的市场简报与宏观分析
- 在 Telegram 用自然语言记录交易并触发个股分析
- 追踪 AI 买卖建议的结果与命中率

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L16: Twice a week, Velora collects market data for your entire portfolio, pulls macroeconomic indicators, searches for r
> L118: Velora does **not** call the Claude API directly. It shells out to Claude Code CLI in `--print` mode — no API key 

## 星数曲线

```mermaid
xychart-beta
    title "Kingler16/Velora 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-30"]
    y-axis "stars" 46 --> 53
    line [47, 48, 47, 49, 50, 51, 52, 52]
```

2026-10-28 47 → 2026-11-30 52（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `817075a79a1c` · [字段定义](../../DATASET.md)*
