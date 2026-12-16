# webkubor/vite-plugin-agent-eyes

⭐ 81 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/webkubor/vite-plugin-agent-eyes) · [官网](https://webkubor.github.io/vite-plugin-agent-eyes/) · 个人维护 · 中文 README

**给 AI agent 提供网站运行时遥测的 Vite 调试插件**

以 Vite 插件形式接入开发环境，为 AI agent 生成结构化的运行时日志、错误信息、API 与代理层日志、页面截图，并在网页右下角提供人类可视化面板。核心机制包括：agentProxy() 记录本地开发中 Set-Cookie/Cookie 代理链路并修正常见 Domain/Secure/SameSite 问题；提交前 Guard 检查设计 token 硬编码与环境文件分叉；截图仅在 CDP 找到唯一匹配项目与路由的页面时生成。运行时日志、面板与截图仅在 dev 环境生效。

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

- 结构化错误、API、交互与代理层日志供 agent 读取
- agentProxy() 记录并修复本地 HTTP 开发的 cookie 属性问题
- 按项目与路由匹配标签页的截图（需浏览器开放 CDP）
- 提交前 Guard 拦截环境文件分叉与硬编码颜色

## 适用场景

- 让 agent 在本地开发中直接读取结构化日志排查错误
- 调试本地开发代理链路上的 401/Cookie 问题
- 提交前检查设计 token 硬编码与环境变量一致性

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  让 AI agent 看见正在运行的网站。运行时错误、接口、路由和页面截图落成可读线索；人打开网页就能看见可视化面板。
> L46: 启动 `vite dev`，终端会显示项目概况，网页右下角会出现 **Agent Eyes**。已有 Vite 代理想查 cookie 和代理请求时，可以把 target 包成 `agentProxy()`；基础接入不需要代理配置

## 星数曲线

```mermaid
xychart-beta
    title "webkubor/vite-plugin-agent-eyes 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 19 --> 112
    line [105, 84, 26, 37, 41, 42, 57, 61, 64, 67, 70, 74, 77, 78, 81, 81]
```

2026-11-17 105 → 2026-12-16 81（-24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cc83a95e3c65` · [字段定义](../../DATASET.md)*
