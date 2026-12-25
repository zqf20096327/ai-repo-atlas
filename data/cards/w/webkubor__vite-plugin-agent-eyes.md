# webkubor/vite-plugin-agent-eyes

⭐ 71 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/webkubor/vite-plugin-agent-eyes) · [官网](https://webkubor.github.io/vite-plugin-agent-eyes/) · 个人维护 · 中文 README

**给 Vite 项目的 AI agent 提供运行时遥测的插件**

以 Vite 插件形式接入 dev 流程：把运行时错误、API 与代理层请求日志、路由与页面截图输出为结构化内容供 AI agent 读取，人可在网页面板查看。包含 agentProxy() 记录并修复本地 HTTP 开发环境的 cookie 属性问题、提交前 Guard（硬编码 design token 检查、i18n 语言包 key 与占位符一致性检查、真实浏览器渲染级视觉门禁）。日志/面板/截图仅在 dev 生效；Chrome 截图需浏览器开放 CDP。React/Vue/Svelte/Solid 及原生 JS 可用，CI 验证 Vite 4–8，安装声明 vite >=4 <10。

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

- 结构化运行时错误/API/交互日志供 agent 读取
- agentProxy() 记录 cookie 链路并修复本地开发环境的 Domain/Secure/SameSite 问题
- 提交前 Guard：design token、i18n 语言包一致性、真实浏览器视觉门禁
- 按项目与路由唯一匹配的 CDP 页面截图

## 适用场景

- 让 AI agent 排查本地 Vite 项目的运行时错误与 401/cookie 问题
- 提交前拦截环境文件分叉、硬编码颜色与语言包缺 key
- CI 中对多项目做渲染级 UI 视觉门禁

## 场景标签

`LLM 可观测性` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  让 AI agent 看见正在运行的网站。运行时错误、接口、路由和页面截图落成可读线索；人打开网页就能看见可视化面板。
> L28: |复现错误后翻散落的 console 和网络请求|结构化错误、API、交互与代理层日志留给 agent 自己读|

## 星数曲线

```mermaid
xychart-beta
    title "webkubor/vite-plugin-agent-eyes 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 36 --> 99
    line [41, 42, 57, 61, 64, 67, 70, 74, 77, 78, 81, 84, 90, 92, 94, 71]
```

2026-11-26 41 → 2026-12-25 71（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3ecabd293fbd` · [字段定义](../../DATASET.md)*
