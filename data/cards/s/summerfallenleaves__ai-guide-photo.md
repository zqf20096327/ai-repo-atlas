# summerfallenleaves/ai-guide-photo

⭐ 3 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/summerfallenleaves/ai-guide-photo) · 个人维护 · 中文 README

**面向普通人的 AI 拍照引导 Android 相机 App**

基于 Expo/React Native 与自研 Camera2 原生模块的 Android 摄影助手。取景时每 3 秒抓帧，由 DeepSeek 生成一条可执行的调整建议，并可自动下发 ISO/快门/白平衡等参数到相机；拍后给出评分、复盘与可一键应用的拍摄参数，附按天分组的拍照历史与本地成长统计。无自建服务器，API Key 加密存于手机本地直连 DeepSeek；不填 Key 时相机功能仍全部可用，仅 AI 部分隐藏。仅支持 Android，提供 APK 安装或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 取景时实时给一条建议并可直接把参数下发给相机（带防抖与范围保护）
- 拍后点评含评分、三档 verdict 结论与可一键应用的拍摄参数
- 自研 Camera2 模块（Kotlin），支持专业参数面板与实时直方图
- 纯本地运行，API Key 加密存手机，无自建服务器

## 适用场景

- 取景时想知道该往哪挪、光在哪边的普通拍照者
- 拍完想得到评分和下次能改的具体动作
- 想记录拍摄成长趋势与最常出问题的维度

## 场景标签

`AI 助手` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L10: 举起手机取景时,实时告诉你"该往哪挪、该蹲多低、光在哪边",按下快门后再给一次复盘——
> L14: - 纯本地运行:**没有自建服务器**,请求由手机直接发往 DeepSeek
> L70: |取景建议|每 3 秒抓一帧预览画面,给**一条**最值得改的建议|

## 星数曲线

```mermaid
xychart-beta
    title "summerfallenleaves/ai-guide-photo 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `235ef9bd72fe` · [字段定义](../../DATASET.md)*
