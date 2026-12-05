# oxylabs/agent-skills

⭐ 865 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/oxylabs/agent-skills) · 组织维护

**Oxylabs 产品的官方 Agent skills 集：让 AI 代理接入代理与抓取服务**

Oxylabs 官方发布的 agent skills 集合，包含 5 个技能：Proxies（带地理定位、IP 轮换与会话保持的多类代理网络）、Web Unblocker（处理指纹、JS 渲染与验证码）、Web Scraper API（40+ 目标的结构化 JSON 解析抓取）、Agent Browser（经 CDP 供 Playwright/Puppeteer 使用的远程浏览器）与 Video Data（视频元数据、字幕、搜索与高带宽下载）。每个技能以结构化指令形式供 AI 代理调用，通过 .env 环境变量认证，需 Oxylabs 账号凭据方可使用。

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

- 5 个 skills：Proxies、Web Unblocker、Web Scraper API、Agent Browser、Video Data
- 提供产品路由表，按任务类型选择对应服务
- 统一通过 .env 环境变量认证
- 支持 Claude Code 插件市场安装与通用 agents 的 npx 安装

## 适用场景

- 让 AI 代理通过住宅/数据中心代理抓取受保护网页
- 从 40+ 支持目标获取结构化 JSON 数据
- 为 Playwright/Puppeteer 自动化配置远程浏览器
- 提取 YouTube 元数据、字幕与视频下载

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Official agent skills for Oxylabs products. Each skill provides structured instructions that AI agents can use to i
> L12: ## Available Skills

## 星数曲线

```mermaid
xychart-beta
    title "oxylabs/agent-skills 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-10", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 864 --> 879
    line [878, 876, 877, 878, 873, 870, 869, 868, 869, 868, 866, 865, 865]
```

2026-11-02 878 → 2026-12-05 865（-13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2cab2c008db1` · [字段定义](../../DATASET.md)*
