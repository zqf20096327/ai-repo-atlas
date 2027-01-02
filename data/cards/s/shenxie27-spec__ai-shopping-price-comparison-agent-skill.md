# shenxie27-spec/ai-shopping-price-comparison-agent-skill

⭐ 4 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shenxie27-spec/ai-shopping-price-comparison-agent-skill) · [官网](https://api.solzero.top/ecom-rebate-app/) · 个人维护 · 中文 README

**面向普通购物者的淘宝/拼多多 AI 比价与找低价 Agent Skill**

以手机静态网页加 Agent Skill 两种形式提供电商比价：手机端打开网页即可搜索关键词、粘贴商品链接做跨平台同款比价，浏览每 30 分钟生成的精选榜单，点击按钮跳转淘宝/拼多多 App 下单。电脑/Agent 端要求 Node.js 24+ 与支持 SKILL.md 的 Agent，通过公共网关获取结果，返回 picks/candidates/buyUrl 等结构化字段。不自动下单，不索要账号密码；截图识图与购物账号配置为可选增强。京东暂未启用。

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

- 关键词 AI 选品：按预算/品牌/规格要求在淘宝/天猫、拼多多筛选、评分并给出推荐款
- 同款比价：商品链接或名称跨平台找低价候选并标出每平台最低
- 截图识图找同款（绑定视觉 API 后，电脑端 shop.mjs vision）
- 手机端为纯静态页面，无需安装、注册或 API Key

## 适用场景

- 手机上搜商品关键词找低价购买链接
- 粘贴已有商品链接或截图找同款低价
- 浏览服务器定时生成的品类精选榜单

## 场景标签

 · 领域:电商/购物助手

## 证据(README 行号)

> L3: 在手机上打开网页，直接说想买什么，AI 帮你到 **淘宝 / 天猫、拼多多** 找低价、
> L72: 要求：**Node.js 24+**，能读取 `SKILL.md` 的 Agent（如 DeepSeek Harness / DSH）。

## 星数曲线

```mermaid
xychart-beta
    title "shenxie27-spec/ai-shopping-price-comparison-agent-skill 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `09e66114c634` · [字段定义](../../DATASET.md)*
