# haydenbleasel/pikku

⭐ 16 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/haydenbleasel/pikku) · [官网](https://pikku.world/) · 个人维护

**面向旁观者的常驻自主 AI 水豚模拟世界**

Pikku 是一个运行在模拟小岛上的自主 AI 生物项目：世界为确定性模拟（八处地点、五种需求、天气、潮汐与真实时间时钟），语言模型作为"心智"周期性读取世界状态并决定下一步行为，配以日记式记忆存储与睡眠时筛选机制；外部能力包括网络查询、每日工作台制作与读取访客礼物，可选接入 X 账号发帖与回复。整体部署在 Cloudflare（Worker + Durable Object），提供浏览器 3D 视图、日记、画廊与管理页面。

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

- 语言模型心智周期性观察世界并自主决定行为，无预设脚本
- 确定性模拟世界：八处地点、五种需求、天气、潮汐与真实日历
- 日记式记忆与睡眠期筛选机制
- 全部运行于 Cloudflare Worker 与 Durable Object

## 适用场景

- 旁观一个自主 AI 生物的日常行为
- 观看 Pikku 的日记、记忆与画廊
- 部署并运行一个自己的模拟 AI 生物世界

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Pikku is an autonomous capybara: an always-on AI creature living on a small simulated island. The world keeps runnin
> L25: - **A mind.** A language model that is shown the world every so often and picks one thing to do. Nothing Pikku says

## 星数曲线

```mermaid
xychart-beta
    title "haydenbleasel/pikku 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 3 --> 17
    line [4, 11, 12, 13, 14, 15, 16]
```

2026-12-09 4 → 2026-12-28 16（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8a2192147219` · [字段定义](../../DATASET.md)*
