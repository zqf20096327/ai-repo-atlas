# jackwener/boss-cli

⭐ 1,107 · Python · 推送 2026-12-30 · [GitHub](https://github.com/jackwener/boss-cli) · 个人维护 · 中文 README

**求职者与招聘方在终端管理 BOSS 直聘的 CLI 工具**

通过逆向工程 API 实现的 BOSS 直聘命令行客户端：求职端支持关键词搜索（城市/薪资/经验等多维筛选）、个性化推荐、职位详情导出、浏览历史、投递记录、面试邀请、批量打招呼；招聘方模式支持查看已发布职位、搜索与管理候选人及导出数据。认证支持从 10+ 浏览器自动提取 Cookie、二维码登录，内置高斯抖动延迟与限流退避等防风控机制。提供结构化 JSON/YAML 输出与 SKILL.md，供 AI agent 调用。依赖浏览器 Cookie 会话，会话过期需重新登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 求职端与招聘方模式双端命令：搜索、推荐、打招呼、候选人管理与 CSV/JSON 导出
- 多浏览器 Cookie 自动提取与二维码扫码登录，Cookie 7 天自动刷新
- 防风控机制：高斯抖动延迟、限流指数退避、浏览器指纹头
- 统一结构化输出 envelope（{ok, schema_version, data}），附带 SKILL.md 供 AI agent 使用

## 适用场景

- 在终端按城市薪资筛选搜索职位并批量打招呼
- 导出已投递职位或候选人数据为 CSV/JSON
- 让 Claude Code 等 AI agent 代为执行职位搜索与管理

## 场景标签

 · 领域:职业招聘/效率工具

## 证据(README 行号)

> L7: A CLI for BOSS 直聘 — search jobs, view recommendations, manage applications, chat with recruiters, **and manage candi
> L33: - 🤖 **Agent-friendly** — structured output envelope (`{ok, schema_version, data}`), Rich output on stderr
> L149: boss-cli ships with a `SKILL.md` that teaches AI agents how to use it.

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/boss-cli 星数(近 18 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1079 --> 1108
    line [1081, 1082, 1085, 1086, 1088, 1091, 1092, 1091, 1092, 1093, 1095, 1096, 1098, 1099, 1101, 1105, 1106, 1106]
```

2026-12-10 1,081 → 2027-01-02 1,106（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `95fdc4c0054a` · [字段定义](../../DATASET.md)*
