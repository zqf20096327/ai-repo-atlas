# Mars-Sea/dsh-commandcode-provider

⭐ 501 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Mars-Sea/dsh-commandcode-provider) · [官网](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) · 个人维护 · 中文 README

**给 dsh 接入 Command Code 模型的非官方 provider 插件**

面向 DeepSeek Harness (dsh) 的 LLM provider 插件，通过一条 `dsh plugin add` 安装 `commandcode` provider 路由并拉取实时模型目录。功能包括账户（API key/浏览器登录/实时配额）管理、按订阅档位与高峰/低谷标注的模型选择器、多账户轮换与专属模型路由、用量仪表盘（/commandcode）、会话成本估算、推理力度与图像输入、经 Command Code 端点的 web_search，以及可选 ZDR 路由。要求 dsh 0.2.2-rc.1 起与 Node.js 24.9+；为社区集成，需自备 Command Code 账户与 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 `dsh plugin add` 安装 provider 路由与实时模型目录
- 多账户轮换：配额耗尽自动切换，可固定偏好账户或路由专属模型
- /commandcode 用量仪表盘与会话/轮次成本估算
- 标注订阅档位、FREE 徽章、高峰/低谷、图像与上下文窗口的模型选择器

## 适用场景

- 在 dsh Web/TUI 中通过 Command Code 账户调用 deepseek 系模型
- 管理多个 Command Code 订阅账户并自动轮换配额
- 按计划档位与高峰定价挑选模型并估算会话成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Unofficial DeepSeek Harness LLM provider plugin for **Command Code**, ported from pi-commandcode-provider (MIT).
> L31: - **Plugin bundle** — one `dsh plugin add` installs a `commandcode` provider route with the live model catalog.
> L40: - **Web search** — the dsh `web_search` tool is served by Command Code (`/v1/web-search`) with the same key and end

## 星数曲线

```mermaid
xychart-beta
    title "Mars-Sea/dsh-commandcode-provider 星数(近 19 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 427 --> 507
    line [433, 465, 473, 474, 477, 482, 483, 486, 487, 488, 489, 490, 491, 494, 495, 497, 496, 499, 501]
```

2026-11-06 433 → 2026-12-06 501（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `81c4993b996d` · [字段定义](../../DATASET.md)*
