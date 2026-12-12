# regrevia/Oxrail

⭐ 87 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/regrevia/Oxrail) · [官网](https://regrevia.com/oxrail) · 个人维护 · 中文 README

**为 agent 提供受限浏览器控制层：驱动已登录 Chrome 并约束其行为**

Oxrail 是面向 agent 的浏览器控制层，通过 MCP stdio 提供四十个工具，驱动用户已登录的 Chrome：只开一个固定分组内的标签页，在字符预算内读取页面，将控件带编号返回并按编号点击，拒绝操作其他标签页。可安装为 Codex 插件或 DeepSeek Harness 插件。通过 doctor 脚本做安装与就绪检查，生命周期状态从 INSTALLED 到 VERIFIED 分级声明；当前 alpha 版本为被动适配，保护能力默认标记 INACTIVE/ADVISORY_ONLY，不自动信任 hook，失败时回退到原生 Computer Use。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四十个 MCP stdio 工具驱动已登录 Chrome，无需第二浏览器或导出 cookie
- 标签页固定在 Oxrail 分组内，指向其他标签页的请求被拒绝
- doctor 就绪检查与三级生命周期状态（INSTALLED/CONFIGURED/VERIFIED）
- 支持 Codex CLI 与 Claude Code 等多 agent 共享一份安装

## 适用场景

- 让 agent 在已登录的浏览器里执行网页操作而复制 profile
- 限制 agent 浏览器行为范围，避免触碰用户自己的窗口
- 为多个 agent（Codex/Claude Code）复用同一份浏览器控制插件

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: Oxrail drives the Chrome you are already signed in to, from the agent. It opens one tab,
> L17: dsh plugin --profile web add oxrail-dsh     # the same thing as one DeepSeek Harness plugin
> L20: Forty tools over MCP stdio. The tab lives in a visible group named `Oxrail`; a request

## 星数曲线

```mermaid
xychart-beta
    title "regrevia/Oxrail 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 86 --> 88
    line [87, 87]
```

2026-12-10 87 → 2026-12-12 87（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `1c2241002914` · [字段定义](../../DATASET.md)*
