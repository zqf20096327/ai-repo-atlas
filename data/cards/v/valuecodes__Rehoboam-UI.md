# valuecodes/Rehoboam-UI

⭐ 42 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/valuecodes/Rehoboam-UI) · [官网](https://rehoboam.valuecodes.fi) · 个人维护

**复刻《西部世界》Rehoboam 界面的 React 时间线可视化应用**

pnpm monorepo，包含 React Web UI、Cloudflare Worker API 与定时任务三个工作区。UI 以 Rehoboam 风格动画展示重大世界事件时间线，并通过同步标注展示活动信号；API 提供 events 端点，Jobs Worker 按 cron 定时调度。工程化程度较高：Turborepo 缓存、type-aware oxlint、knip、Vitest、Playwright 截图工具、gitleaks 密钥扫描与 CodeQL CI，部署目标为 Cloudflare Pages 与 Workers。README 未提及任何模型推理或 LLM 调用。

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

- Rehoboam 风格动画的世界事件时间线与同步标注信号
- monorepo 三工作区：Web UI + Cloudflare Worker API + 定时 Jobs Worker
- Playwright 场景截图工具支持视口与 settle 参数配置
- CI 覆盖 typecheck/lint/test/e2e/CodeQL/gitleaks，部署到 Cloudflare Pages

## 适用场景

- 查看以 Rehoboam 界面风格呈现的世界大事时间线
- 作为 React 19 + Cloudflare Workers 的前端项目工程化参考
- 本地开发/预览并部署到 Cloudflare Pages

## 场景标签

 · 领域:前端可视化/娱乐主题应用

## 证据(README 行号)

> L3: A pnpm monorepo with a Rehoboam-style React UI, a Cloudflare Worker API, and a scheduled Cloudflare Worker jobs serv
> L7: - Explore a timeline of major world events with Rehoboam-style animation.
> L8: - Inspect active signals through synchronized callouts.

## 星数曲线

```mermaid
xychart-beta
    title "valuecodes/Rehoboam-UI 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-02", "2026-12-01"]
    y-axis "stars" 41 --> 44
    line [42, 43, 42, 42]
```

2026-10-29 42 → 2026-12-01 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 low · 依据 README sha `0ce1e5ea010f` · [字段定义](../../DATASET.md)*
