# antomanc/kateki

⭐ 5 · Kotlin · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/antomanc/kateki) · [官网](https://kateki.antomanc.com) · 个人维护

**Android 本地优先 AI 卡路里记录与宏量营养素追踪应用**

开源 Android 应用，通过文字、语音、拍照或条形码记录餐食；LLM 仅负责识别食物与克数，卡路里、宏量与 34 种微量营养素来自 USDA、自建表与 Open Food Facts 的本地数据库，由 Kotlin 端上确定性计算并做 Atwater 校验。支持自适应 TDEE 与减脂/增肌阶段管理、EWMA 体重趋势、桌面小组件与 Health Connect 同步。无账号、无遥测，自带 AI 密钥，也可完全离线使用；发布签名的 APK，从源码构建需 JDK 21 与 Android SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型识别食物、营养数值取自 USDA/自建表/Open Food Facts 本地数据库并端上计算
- 多种零 token 快捷路径：称重直接记录、条形码、常用餐食、克数编辑
- 自适应 TDEE 与多阶段饮食管理，含 EWMA 体重趋势与 7 项代谢护栏
- 开放评测脚本，可对任意 provider 或本地模型复跑估算基准

## 适用场景

- 用拍照或语音快速记录每日餐食与宏量营养素
- 管理减脂/增肌饮食阶段并追踪体重趋势
- 无账号、数据仅存本地的隐私优先饮食记录
- 接入自有 Ollama/vLLM 等本地模型完成餐食估算

## 场景标签

 · 领域:健康/饮食追踪

## 证据(README 行号)

> L3:  An open-source, local-first AI calorie tracker and adaptive TDEE coach for Android.
> L20: - **Yours forever.** 100% GPL-3.0, zero Google Play Services, no account, no ads, no telemetry. Bring your own AI k
> L128: - **Self-hosted / local:** pick **Custom OpenAI-compatible** and point it at Ollama, llama.cpp, vLLM, or your own 

## 星数曲线

```mermaid
xychart-beta
    title "antomanc/kateki 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-14 3 → 2026-12-17 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4b350fa33606` · [字段定义](../../DATASET.md)*
