# browserbase/stagehand

⭐ 26,284 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/browserbase/stagehand) · [官网](https://stagehand.dev) · 组织维护

**给开发者的浏览器 agent SDK：自动化网页操作与数据抽取**

面向 TypeScript、Python 和 Go 的浏览器自动化 SDK，提供 Playwright 风格 API（goto/click/locator/screenshot）与 act、observe、extract 三个自然语言驱动的动作方法，用于网页交互与结构化数据抽取。通过可访问性树裁剪控制 agent 上下文的 token 消耗，站点变化时自动刷新动作实现。支持本地运行（需安装 Chrome，本地使用无需 LLM key 与 Browserbase 账号）或接入 Browserbase 云浏览器，并提供 browse CLI、托管 MCP 服务器、无需浏览器的 Search/Fetch 接口。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.6 天,年发版 49,47 位贡献者
- 涨星:近 1 天 **+21**(自 20261016 起算)
- 安装:pypi 包 `stagehand` 月下载 1,271,610
- 平台:— · 协议:MCP

## 能力要点

- act/observe/extract 三个自然语言方法驱动浏览器操作与数据抽取
- Playwright 风格 API，覆盖 TypeScript、Python、Go 三种语言
- 可访问性树裁剪控制 agent token 消耗；站点变化时自愈刷新动作
- 提供本地 CLI、托管 MCP 服务器与 Browserbase 云浏览器三种运行方式

## 适用场景

- 让 AI agent 在浏览器中自动完成网页操作与信息抽取
- 批量从网站提取结构化数据
- 为编码代理配置浏览器操作工具（browse CLI/MCP）
- 用自然语言编写并维护网页自动化流程

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Stagehand is the SDK for browser agents
> L33: ## AI that uses the browser like humans.
> L99:  The Playwright-style methods you and your agents already know: <code>goto</code>, <code>click</code>, <code>locato

## 星数曲线

```mermaid
xychart-beta
    title "browserbase/stagehand 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 25955 --> 26300
    line [25983, 25992, 26005, 26021, 26035, 26051, 26061, 26072, 26082, 26091, 26095, 26105, 26111, 26115, 26125, 26144, 26160, 26167, 26172, 26182, 26200, 26229, 26238, 26253, 26262, 26272, 26272]
```

2026-11-08 25,983 → 2026-12-08 26,272（+289）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `df283af22ab9` · [字段定义](../../DATASET.md)*
