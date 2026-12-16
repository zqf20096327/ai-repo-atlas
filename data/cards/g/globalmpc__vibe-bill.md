# globalmpc/vibe-bill

⭐ 65 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/globalmpc/vibe-bill) · 个人维护

**Claude Code 技能：估算 vibe-coded 应用在多用户量下的月度运行成本**

以 Claude Code 技能（/vibe-bill）形式运行：读取项目代码，识别 AI 调用（OpenAI/Anthropic/Google/OpenRouter）与带免费层的服务（Supabase/Vercel/Clerk/Resend/Stripe），按 100 到 10 万用户四档估算月度账单，标记抬升成本的代码模式（如无缓存重复请求、无速率限制的公开端点），并生成可分享的账单图片与 Markdown 报告。价格来自 OpenRouter 列表并标注日期，金额计算由代码完成而非 AI 生成。不读取 .env 值、不修改代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 100/1k/10k/100k（或自定义）用户档估算月度运行成本，输出账单图片与报告
- 标记抬升账单的代码模式：每次击键调用 AI、重复请求无缓存、无速率限制端点等
- 价格标注来源与检查日期，超过 30 天标记 may be outdated
- 不读取 .env 内容、不修改代码，金额计算全部由代码完成

## 适用场景

- 用 AI 写完应用后，估算上线后不同用户量下的月度账单
- 排查代码里悄悄烧钱的 AI 调用与服务用法
- 生成账单图片分享给团队或社交平台

## 场景标签

 · 领域:开发者工具/成本估算

## 证据(README 行号)

> L9: vibe-bill is a Claude Code skill. Type `/vibe-bill` in your project and it:
> L11: - estimates your monthly bill at 100, 1,000, 10,000 and 100,000 users (or any user counts you choose, see below),
> L12: - points out the things in your code that make the bill bigger than it needs to be,

## 星数曲线

```mermaid
xychart-beta
    title "globalmpc/vibe-bill 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-14", "2026-12-16"]
    y-axis "stars" 29 --> 68
    line [32, 42, 50, 52, 54, 56, 62, 63, 64, 65, 65]
```

2026-11-17 32 → 2026-12-16 65（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e6c3675c6fa9` · [字段定义](../../DATASET.md)*
