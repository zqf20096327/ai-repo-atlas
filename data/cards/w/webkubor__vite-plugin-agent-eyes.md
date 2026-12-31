# webkubor/vite-plugin-agent-eyes

⭐ 83 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/webkubor/vite-plugin-agent-eyes) · [官网](https://webkubor.github.io/vite-plugin-agent-eyes/) · 个人维护 · 中文 README

**让 AI agent 读取运行时日志与错误快照的 Vite 插件**

以 Vite 插件形式接入开发流程：为 AI agent 输出结构化的运行时错误、API、交互与代理层日志，提供按项目与路由匹配的页面截图、本地 cookie 修复（agentProxy）、提交前硬拦截（设计 token、i18n key、静态资源）与真实浏览器视觉门禁。面板与日志仅在 dev 模式生效，截图需浏览器开放 CDP；React/Vue/Svelte/Solid 可用，CI 验证 Vite 4–8。面向使用 AI agent 参与前端开发的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化运行时日志与错误快照，供 agent 直接读取
- agentProxy 记录 cookie 代理链路并修正 Domain/Secure/SameSite 问题
- 提交前 Guard：设计 token、i18n key、静态资源检查可阻断提交
- visual-gate 双驱动渲染级视觉门禁，可选串联 mlx-vlm-kit 离线审图

## 适用场景

- 排查代理请求 401 时让 agent 读到完整 cookie 链路而非盲猜
- 提交前拦截硬编码颜色与语言包缺失 key
- CI 中对明暗主题与悬停态做渲染级视觉阻断

## 场景标签

 · 领域:开发者工具/前端工程化

## 证据(README 行号)

> L5:  让 AI agent 看见正在运行的网站。运行时错误、接口、路由和页面截图落成可读线索；人打开网页就能看见可视化面板。
> L34: |复现错误后翻散落的 console 和网络请求|结构化错误、API、交互与代理层日志留给 agent 自己读|
> L37: **一次接入，默认开启。** 除了 Chrome 截图需要浏览器开放 CDP，其余能力开箱即用；不需要的能力可单独关闭。

## 星数曲线

```mermaid
xychart-beta
    title "webkubor/vite-plugin-agent-eyes 星数(近 19 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 37 --> 99
    line [42, 57, 61, 64, 67, 70, 74, 77, 78, 81, 84, 90, 92, 94, 71, 73, 75, 77, 83]
```

2026-12-01 42 → 2026-12-31 83（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `9b8081d12516` · [字段定义](../../DATASET.md)*
