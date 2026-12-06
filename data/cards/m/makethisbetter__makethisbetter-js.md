# makethisbetter/makethisbetter-js

⭐ 98 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/makethisbetter/makethisbetter-js) · [官网](https://makethisbetter.dev) · 个人维护

**给 Web 应用嵌入截图标注反馈组件并生成 AI 分诊任务**

面向用 AI agent 交付 Web 产品的团队：在页面嵌入两行代码后，用户可对问题元素做标注截图、录制约 60 秒 rrweb 交互回放并附评论提交；SDK 自动收集控制台错误、DOM 状态、浏览器信息与挫败感信号（狂点、死链、表单失败等），提交前可由 AI 追问一次澄清。支持 7 种语言、JWT 身份验证、敏感数据固定过滤，可对接自建后端；AI 分诊、看板与 GitHub/Linear 同步由云端平台提供。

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

- 元素标注截图与 rrweb 交互回放（≤60 秒，凭证固定过滤，不可通过配置关闭）
- 6 类挫败感信号检测并主动弹出反馈入口
- AI 分诊将反馈转为结构化任务供 Claude Code/Cursor/Codex 领取
- 支持 React/Vue/Astro/Rails/静态站点与自建后端对接

## 适用场景

- 让用户用截图标注报告线上 bug
- 把用户反馈自动转成编码 agent 可执行的任务
- 检测用户挫败行为并主动收集反馈
- 自托管时按规范实现后端接收提交

## 场景标签

 · 领域:开发工具/用户反馈

## 证据(README 行号)

> L5:  Feedback widget with screenshots, annotations, and AI triage.
> L20: This widget gives your users a way to report exactly what went wrong — annotated screenshot, console errors, DOM st
> L334: The cloud platform at makethisbetter.dev adds AI triage, dashboard, GitHub/Linear sync, and email notifications on

## 星数曲线

```mermaid
xychart-beta
    title "makethisbetter/makethisbetter-js 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-25", "2026-12-04", "2026-12-06"]
    y-axis "stars" 92 --> 99
    line [93, 96, 97, 98, 98]
```

2026-11-06 93 → 2026-12-06 98（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `329f25bdf715` · [字段定义](../../DATASET.md)*
