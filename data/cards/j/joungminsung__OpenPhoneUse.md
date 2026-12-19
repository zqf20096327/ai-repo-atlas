# joungminsung/OpenPhoneUse

⭐ 239 · Kotlin · MIT · 推送 2026-12-19 · [GitHub](https://github.com/joungminsung/OpenPhoneUse) · [官网](https://joungminsung.github.io/OpenPhoneUse/) · 个人维护

**在手机上直接运行 AI agent，替用户读屏、点按、输入、切换应用**

开源 Android 应用（Kotlin/Jetpack Compose），通过 AccessibilityService 读取无障碍树与截图（Set-of-Mark 标号），由所选大模型返回工具调用，经风险检查后由无障碍服务执行点按、输入、滚动与切应用，全程在手机上完成，无需 PC、root、ADB 或 Shizuku。模型可接入 ChatGPT 套餐、OpenAI/Claude/Grok/Gemini API key 或任意 OpenAI 兼容服务器；付费、改安全设置、删除、发送等操作强制确认卡片，密码由用户手动输入。提供 APK 下载，也可自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无障碍树+截图双通道读屏，Set-of-Mark 标号供模型按编号操作
- 风险标签+RiskGuard 关键词的强制确认机制（支付/删除/发送等）
- update_plan 清单与旧屏摘要机制支持长任务
- 主模型可经 delegate 工具把重复操作交给轻量辅助模型

## 适用场景

- 用自然语言让 AI 一次性完成设置、闹钟、勿扰等多步手机操作
- 在已有应用和网页（Chrome）内自动执行查询、比价、填表
- 跨应用链式任务（查日落时间再设闹钟等）

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **OpenPhoneUse is an open-source Android app that lets an AI agent operate your phone like a person: it reads the sc
> L29: Ask in plain language, for example *"Get my phone ready for bed: turn on dark mode, set an alarm for 6:30 AM, and t
> L94: 1. **Read the screen two ways.** Android's AccessibilityService gives the app every window as a tree, compressed in

## 星数曲线

```mermaid
xychart-beta
    title "joungminsung/OpenPhoneUse 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 10 --> 244
    line [29, 32, 34, 38, 42, 46, 49, 54, 58, 65, 69, 75, 79, 87, 92, 98, 107, 115, 122, 128, 139, 147, 158, 168, 184, 225]
```

2026-11-20 29 → 2026-12-19 225（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d5aabb42c2b2` · [字段定义](../../DATASET.md)*
