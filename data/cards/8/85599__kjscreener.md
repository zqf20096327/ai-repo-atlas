# 85599/kjscreener

⭐ 10 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/85599/kjscreener) · [官网](https://in.tradingview.com/u/khushaljain023/) · 个人维护

**NSE 印度股市 CLI 选股器，附 AI 解读与回测**

基于 Python 的终端式 NSE 股票技术扫描工具，菜单驱动流程覆盖自选列表筛选、指数与大宗商品偏向扫描、反转信号、策略回测。技术指标包括可选择时周期的 RSI(14)/ADX/DI、三种枢轴体系与支撑阻力汇总；扫描或回测命中后可通过 Twilio 或 pywhatkit 发送 WhatsApp 通知。AI 部分通过 Gemini/Ollama/OpenAI 三种可选后端，将已计算的技术指标数值转为自然语言的 Gap-Up/Gap-Down 与 BTST/STBT 解读。数据源为 yfinance，需 Python 环境安装依赖后运行；README 明确仅供学习，不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 菜单驱动的 CLI 扫描流程：选股、指数、反转信号、回测
- AI 后端可选 Gemini / Ollama (llama3.2) / OpenAI
- WhatsApp 通知支持 Twilio 与 pywhatkit 两种通道
- --demo 模式使用合成数据，无需联网即可运行

## 适用场景

- 按自选列表和指标条件批量筛选 NSE 股票
- 回测突破/整固等技术策略并记录表现
- 用本地 Ollama 模型为指标数值生成文字解读
- 定时重扫并通过 WhatsApp 接收新命中提醒

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: A terminal-based NSE stock screener and technical scanner, built from scratch by Khushal Jain. Featuring a fast, men
> L117: Once any provider is configured, `X > Scanners > N > Nifty Prediction
> L122: **What this is, honestly:** the AI is reading the SAME numbers already

## 星数曲线

```mermaid
xychart-beta
    title "85599/kjscreener 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `17e8838e1fd9` · [字段定义](../../DATASET.md)*
