# haydenbleasel/pikku

⭐ 18 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/haydenbleasel/pikku) · [官网](https://pikku.world/) · 个人维护

**给观众观看的常驻自主 AI 水豚与模拟小岛**

Pikku 是运行在模拟小岛上的常驻自主 AI 生物：确定性模拟世界（九个地点、五种需求、天气、潮汐与真实时间流速）持续运行，语言模型作为其"心智"周期性观察世界状态并决定下一步行为，输出内容不由脚本预设。配套记忆系统（日记与睡眠时筛选的记忆库）、3D 浏览器查看器、可选 X 发帖，以及通过 post office 与其他同类生物通信的机制。部署于 Cloudflare Workers 与 Durable Objects，提供本地开发模式，无 API key 时使用脚本替身心智。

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

- 语言模型心智周期性观察世界并自主决策，无脚本预设
- 确定性模拟世界含九地点、五需求、天气与真实时间流速
- post office 机制让多只 AI 生物通过域名间信件互通
- 无 API key 时以脚本替身运行，可零成本试用

## 适用场景

- 本地部署并观赏一只自主决策的 AI 生物
- 自建实例并加入 post office 与其他生物通信
- 为 AI 生物接入 X 账号实现自动发帖与回复

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Pikku is an autonomous capybara: an always-on AI creature living on a small simulated island. The world keeps runnin
> L27: - **A mind.** A language model that is shown the world every so often and picks one thing to do. Nothing Pikku says
> L33: Everything runs on Cloudflare: one Worker serves the site, and one Durable Object holds the whole world. The mind r

## 星数曲线

```mermaid
xychart-beta
    title "haydenbleasel/pikku 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 19
    line [4, 11, 12, 13, 14, 15, 16, 18, 18]
```

2026-12-09 4 → 2027-01-02 18（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `243ec669e6d2` · [字段定义](../../DATASET.md)*
