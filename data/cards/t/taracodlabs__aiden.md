# taracodlabs/aiden

⭐ 916 · TypeScript · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/taracodlabs/aiden) · [官网](https://aiden.taracod.com) · 个人维护

**面向个人用户的自主 AI 代理引擎，跨浏览器/终端/文件执行多步任务**

以 npm 运行时形式发布的自主 AI 代理：给定目标后可规划多步作业，操作文件、终端、浏览器、受支持应用、API、仓库与消息通道，并通过 Jobs/Attempts/Effects/Evidence/Verification 等结构追踪执行与结果校验，支持中断恢复。提供 TUI 与浏览器 Workbench 两种界面，支持文件/定时/邮件/Webhook 触发的 daemon 模式与子代理委派。当前公开 npm 发行版仅覆盖 Windows x64 与 Node.js 20/22，桌面安装包、Linux/macOS 原生发行与云版本属独立发布轨道。AGPL-3.0 许可，由个人独立开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 目标→作业→计划→执行→校验的完整任务追踪机制
- 风险分级审批、信任级别、预算与权限范围控制
- 支持 Ollama、自定义端点与订阅登录等多种模型接入方式
- 文件/定时/邮件/Webhook 触发的 daemon 自主模式与子代理委派

## 适用场景

- 让代理审查仓库结构、定位高风险区域并给出证据
- 定位失败测试的根因、修复并重跑相关测试
- 收集资料生成结构化 Markdown 研究报告
- 监控目录新文件并自动执行处理流程

## 场景标签

`AI 助手` `编码 Agent` `代码审查` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L84: > **Aiden is an autonomous AI engine for real computer work.** It can plan multi-step jobs, use your files, termina
> L133: - **Use the models you prefer.** Choose among multiple providers, subscription-backed sign-in where supported, cus
> L175: npm install -g aiden-runtime

## 星数曲线

```mermaid
xychart-beta
    title "taracodlabs/aiden 星数(近 16 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-09"]
    y-axis "stars" 877 --> 919
    line [880, 881, 882, 883, 884, 885, 886, 887, 899, 909, 910, 912, 913, 915, 916, 916]
```

2026-11-10 880 → 2026-12-09 916（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2d5dab497f9c` · [字段定义](../../DATASET.md)*
