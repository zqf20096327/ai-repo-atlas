# pedroaugusto04/Specter

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/pedroaugusto04/Specter) · [官网](https://specterdev.online) · 个人维护

**自托管网站变更监控：URL+提示词建监控，例行检查不调 LLM**

Specter 将任意网页转为受监控的结构化数据源：用户给出 URL 与自然语言提示，AI 模型（Gemini 或 Codex）在首次设置或恢复时编译 CSS 选择器与解析规则；定时检查由 Playwright/无头 Chromium 或 HTTP 直接执行，不调用 LLM。提供可视化 diff、字段级差异、历史趋势、提取方案版本控制与一键回滚；网站改版破坏选择器时执行有界自动恢复并重新合成方案。变更通过 Webhook、Email 或 Telegram 通知。支持 Docker Compose 部署，亦提供 VPS 生产部署指引。采用 Source Available 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 仅用于设置与恢复，例行计划检查零 LLM token 开销
- 网站改版时有界自动恢复自动修复提取方案
- 前后截图对比与字段级结构化 diff
- 提取方案完整版本控制与一键回滚

## 适用场景

- 跟踪商品价格与库存变动并接收通知
- 监控页面改版后自动修复抓取管线
- 自托管在 VPS 上低成本持续监控多个网页

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L15: Specter turns any web page into a monitored, structured data feed from a simple URL and a plain-language prompt (e.
> L17: - **Code-Gen Once, Deterministic Execution**: AI is only invoked during setup or recovery. Routine scheduled checks
> L45: 2. **Deterministic Polling**: Scheduled background workers periodically execute the compiled plan using headless Ch

## 星数曲线

```mermaid
xychart-beta
    title "pedroaugusto04/Specter 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `49dcc6f13135` · [字段定义](../../DATASET.md)*
