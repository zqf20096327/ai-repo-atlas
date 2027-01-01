# Return7-T/yt-decision-scout

⭐ 18 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Return7-T/yt-decision-scout) · 个人维护 · 中文 README

**给 YouTube 封面叠加 Gemini AI 评分的 Chrome 插件**

纯前端 Chrome Manifest V3 扩展，面向 YouTube 观看者与自媒体创作者：调用 Google `v1beta/decisions` 接口对首页瀑布流、订阅流、搜索页和频道页的公开视频进行评分，在封面左上角叠加 0–100 加权分数、S–D 等级与 16 维度拆解卡片。评分缓存在本地浏览器，拖动权重滑块或切换三套预设可实时重算且不重复调用 API；支持自定义是非题维度，自动跳过 Shorts、广告与超时长视频。需自备 Google AI Studio API Key，YouTube 链接直传属未官宣特性，存在接口策略调整风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零下载直传 YouTube 链接，10 秒完成单条长视频评分，输出端计费 $0
- 16 维度正负权重可定制，含软广/标题党扣分项与 3 枚辅助决策标签
- 评分本地缓存，调权重或切换预设实时重算且不重复调用 API
- 角标带悬停守卫，不触发 YouTube 小窗预览，适配深浅色模式

## 适用场景

- 刷 YouTube 首页时快速判断哪些视频值得点开
- 自媒体创作者筛选选题、评估爆款潜力与差异化切入点
- 学习场景下过滤标题党与注水内容

## 场景标签

 · 领域:浏览器扩展/内容筛选

## 证据(README 行号)

> L3: 基于 **Google Gemini Decision 1（`gemini-decision-1`）** 的纯前端 Chrome Manifest V3 浏览器插件。**无需下载视频、无需部署后端**，直接在 YouTube 首页瀑
> L27: - **零下载、10 秒读完长视频**：通过 MV3 Service Worker 直连 Google `v1beta/decisions` 接口传入公开 YouTube 链接，跳过本地下载与转码，输出端收费 `$0`。

## 星数曲线

```mermaid
xychart-beta
    title "Return7-T/yt-decision-scout 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-28", "2027-01-01"]
    y-axis "stars" 11 --> 19
    line [12, 14, 15, 16, 17, 18, 18]
```

2026-12-10 12 → 2027-01-01 18（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `c0470ee76a23` · [字段定义](../../DATASET.md)*
