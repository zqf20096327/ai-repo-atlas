# rockbenben/legend-talk

⭐ 63 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/rockbenben/legend-talk) · [官网](https://talk.newzone.top/) · 个人维护 · 中文 README

**与161位思想家进行多轮AI圆桌辩论的本地优先网页应用**

浏览器端 React 应用：将 2–10 位预设思想家组成多轮辩论，每轮各角色从自身框架发言，AI 主持人归纳分歧并抛出下一轮开放问题。用户可输入话题由 AI 自动组局、手选阵容、随机开局或与单一思想家 1对1 对话；支持中途重定向、编辑重生成、分支、AI 摘要、搜索与分享。local-first 存储于 IndexedDB/localStorage，API key AES 加密，需用户自备 key。MIT 许可，支持 18 种语言界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 161 位预设思想家、15 个领域，可即时创建自定义角色
- AI 主持人逐轮综合分歧并生成下一轮引导问题
- 开箱接入 24 个 provider，兼容任意 OpenAI-compatible API 与本地服务器
- local-first：零 CDN、自托管字体，可离线并在受限 WebView（如微信）中运行

## 适用场景

- 输入一个话题，让观点冲突的思想家自动组局辩论
- 手选 thinkers 组圆桌，在辩论中作为主持人引导方向
- 通过 OpenAI-compatible 地址连接本地模型进行 1对1 对话

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L35: Legend Talk convenes 2–10 historical or contemporary thinkers into a multi-round debate. Each round, every voice ar
> L117: 24 providers out of the box — international, China-based, and aggregators:
> L165: Build and host the `dist/` folder on any static host (Vercel, Netlify, GitHub Pages, …):

## 星数曲线

```mermaid
xychart-beta
    title "rockbenben/legend-talk 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-22", "2026-11-28", "2026-12-06"]
    y-axis "stars" 56 --> 64
    line [57, 58, 59, 60, 61, 62, 63, 63]
```

2026-11-06 57 → 2026-12-06 63（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1e56313753a1` · [字段定义](../../DATASET.md)*
