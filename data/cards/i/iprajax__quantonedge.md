# iprajax/quantonedge

⭐ 15 · Kotlin · MIT · 推送 2026-12-25 · [GitHub](https://github.com/iprajax/quantonedge) · [官网](https://iprajax.github.io/quantonedge/) · 个人维护

**本地运行 AI 的印度股市私人顾问：浏览器/安卓端问询行情**

面向印度股市（NSE/BSE）的个人市场顾问应用，提供浏览器版与 Android 版，AI（Gemma 4 E2B，经 Google LiteRT-LM）在本地设备运行，无账号、无后端服务器。通过自然语言提问生成计划并在本机逐步执行，提供 429 条命令与 1012 个真实数据可视化，覆盖行情分析、回测、筛选、新闻/公告解读、恐惧贪婪指数、税务损失收割等；可只读连接 Zerodha Kite 读取持仓，持仓与对话数据仅留在设备。README 说明 Android 0.13.0 APK 尚未发布，现阶段需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 在本地运行：浏览器内 11 个可选模型或手机端 Gemma 4 E2B
- 429 条命令、1012 个真实数据可视化（720 个由 D3 绘制）
- 只读连接 Zerodha Kite，持仓数据仅在手机上匹配使用
- 端上语音识别与离线语音回复，无云端回退

## 适用场景

- 用自然语言询问印度个股或大盘当日该关注什么
- 在本机对 NSE 三年历史数据做策略回测与筛选
- 只读查看 Kite 持仓的趋势、集中度与风险
- 追踪新闻、交易所公告与 SEBI 监管动态

## 场景标签

`数据分析` `金融量化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Your private market advisor. The AI runs on your own device.
> L6:  Ask about the Indian market in plain words. It makes a plan, runs every step on your device against real NSE and BS
> L13:  AI: on-device
> L56: - **The AI runs on the phone.** Gemma 4 E2B (Google LiteRT-LM), downloaded once and checked by SHA-256. Your questi

## 星数曲线

```mermaid
xychart-beta
    title "iprajax/quantonedge 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 16
    line [4, 11, 13, 14, 15, 15]
```

2026-12-21 4 → 2026-12-26 15（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a6ccd5de9159` · [字段定义](../../DATASET.md)*
