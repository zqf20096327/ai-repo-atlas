# dznass-cmd/RadarRSS

⭐ 69 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/dznass-cmd/RadarRSS) · 个人维护

**跨平台 RSS 阅读器：Gemini AI 策展、摘要与聚合新闻**

实时 RSS/Atom 新闻聚合器，将文章自动归入可定制的分类模块，并提供跨源新闻聚类去重（token 重叠、n-gram、实体匹配、时间衰减等多信号相似度引擎）。接入 Google Gemini 后可生成要点摘要、评估紧迫度并触发突发新闻提醒、即时翻译外文源；无 API key 时核心阅读功能仍完整可用。提供 Windows 安装/便携版、Linux AppImage/deb、Rust/Tauri 轻量二进制与 Android 原生 APK，支持 OPML 2.0 导入导出与 GitHub Releases 自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨源新闻聚类去重，多策略（Balanced/Conservative/Aggressive）可配置
- Gemini 生成执行级要点摘要、紧迫度评估与突发新闻提醒
- Mozilla Readability + DOMPurify 正文提取阅读模式
- Rust/Tauri 版二进制 6.8 MB，宣称较 Electron 少约 50% 内存

## 适用场景

- 聚合多新闻源并自动去重合并同一事件的报道
- 用 AI 摘要快速浏览大量外文科技/财经资讯
- 从 Feedly、Inoreader 等 RSS 服务通过 OPML 迁移订阅
- 在桌面与 Android 设备间使用同一套订阅列表

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: **Real-time intelligent dynamic RSS news aggregator with Google Gemini AI curation, Windows and Linux desktop appli
> L37: - 🧠 **Smart AI Curation (Google Gemini):**
> L42: - 🖥️ **Windows and Linux Desktop App:** High-performance native Electron window with titlebar integration, keyboard
> L109: * Radar RSS works 100% as a full-featured RSS reader without any API keys.

## 星数曲线

```mermaid
xychart-beta
    title "dznass-cmd/RadarRSS 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-11", "2026-11-12", "2026-11-13", "2026-12-06"]
    y-axis "stars" 58 --> 70
    line [59, 60, 66, 69, 69]
```

2026-11-06 59 → 2026-12-06 69（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `71369877d7b6` · [字段定义](../../DATASET.md)*
