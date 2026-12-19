# webkubor/vite-plugin-agent-eyes

⭐ 84 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/webkubor/vite-plugin-agent-eyes) · [官网](https://webkubor.github.io/vite-plugin-agent-eyes/) · 个人维护 · 中文 README

**给 AI agent 提供网站运行时遥测的 Vite 调试插件**

以 Vite 插件形式在 dev 环境采集结构化运行时日志、错误信息、API 与路由记录及页面截图，供 AI agent 读取排查；附带可视化网页面板、CDP 截图（需唯一匹配项目与路由）、agentProxy() 本地 cookie 链路修正，以及提交前 Guard 检查（design token 硬编码、i18n 语言包 key、真实浏览器视觉门禁）。仅 dev 生效，支持 Vite 4–8 与 React/Vue/Svelte/Solid。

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

- 结构化错误/API/代理日志供 agent 直接读取
- 按项目与路由唯一匹配的 CDP 页面截图
- 提交前拦截硬编码颜色、i18n key 缺失
- 视觉门禁双驱动渲染级拦截，可选串联 vlm ui-review 复核

## 适用场景

- 让 AI agent 依据本地 errors.log 与结构化日志排查前端问题
- 调试本地开发环境的 cookie/代理链路 401 问题
- 提交前自动拦截硬编码颜色与语言包缺译

## 场景标签

 · 领域:开发者工具/前端构建工具链

## 证据(README 行号)

> L5:  让 AI agent 看见正在运行的网站。运行时错误、接口、路由和页面截图落成可读线索；人打开网页就能看见可视化面板。
> L28: |复现错误后翻散落的 console 和网络请求|结构化错误、API、交互与代理层日志留给 agent 自己读|
> L33: ## 一分钟接入

## 星数曲线

```mermaid
xychart-beta
    title "webkubor/vite-plugin-agent-eyes 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 19 --> 112
    line [105, 84, 26, 37, 41, 42, 57, 61, 64, 67, 70, 74, 77, 78, 81, 84, 84]
```

2026-11-20 105 → 2026-12-19 84（-21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d14ed2d2a55d` · [字段定义](../../DATASET.md)*
