# webkubor/vite-plugin-agent-eyes

⭐ 87 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/webkubor/vite-plugin-agent-eyes) · [官网](https://webkubor.github.io/vite-plugin-agent-eyes/) · 个人维护 · 中文 README

**为 AI agent 提供运行时调试遥测的 Vite 插件**

Vite 开发期遥测插件：把运行时错误、API 与代理层日志落成结构化文件供 agent 读取，按项目与路由匹配生成带标记的页面截图，并提供可视化面板。附带 agentProxy() 修复本地 HTTP 开发环境的 Cookie 域属性问题，以及提交前 Guard：设计 token、i18n 键占位符、静态资源体积与引用检查，打包期全量复扫 public/。支持 React/Vue/Svelte/Solid 与原生 JS，CI 验证 Vite 4–8。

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

- 结构化错误/API/代理日志与带项目路由标记的页面截图
- agentProxy() 记录并修正本地开发的 Cookie Domain/Secure/SameSite 问题
- 提交前 Guard：设计 token、i18n、静态资源检查，可阻断或仅警告
- 真实浏览器双主题与悬停态视觉门禁 CLI

## 适用场景

- 让 AI agent 直接读取结构化日志排查前端运行时错误
- 排查本地代理请求中的 Cookie 登录态 401 问题
- 提交前拦截硬编码颜色、缺失翻译键与超限静态资源

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  让 AI agent 看见正在运行的网站。运行时错误、接口、路由和页面截图落成可读线索；人打开网页就能看见可视化面板。
> L34: |复现错误后翻散落的 console 和网络请求|结构化错误、API、交互与代理层日志留给 agent 自己读|
> L52: 启动 `vite dev`，终端会显示项目概况，网页右下角会出现 **Agent Eyes**。已有 Vite 代理想查 cookie 和代理请求时，可以把 target 包成 `agentProxy()`；基础接入不需要代理配置

## 星数曲线

```mermaid
xychart-beta
    title "webkubor/vite-plugin-agent-eyes 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 37 --> 99
    line [42, 57, 61, 64, 67, 70, 74, 77, 78, 81, 84, 90, 92, 94, 71, 73, 75, 77, 83, 85, 85]
```

2026-12-03 42 → 2027-01-02 85（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `702e8665d249` · [字段定义](../../DATASET.md)*
