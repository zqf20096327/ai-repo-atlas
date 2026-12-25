# RongleCat/grok-app

⭐ 1,580 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/RongleCat/grok-app) · [官网](https://grok-app.com) · 个人维护 · 中文 README

**为本地 Grok Build CLI 提供桌面 GUI 工作台的开源客户端**

基于 Tauri 2 的开源桌面客户端，为本地 Grok Build CLI（`grok agent stdio`，ACP 协议）提供图形界面：会话与多项目工作区管理、agent 流式时间线、细粒度权限模式（Ask/YOLO 等）、内置 CodeMirror 6 编辑器与 Git diff 审阅、媒体预览、MCP/插件管理、定时自动化任务，并可将本地 agent 桥接到 11+ 即时通讯渠道及移动端 Web 镜像。非官方 xAI 产品，不捆绑模型后端，所有推理与工具执行通过用户已安装的 grok CLI 完成。提供 macOS/Windows/Linux 预构建安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 协议对接 grok agent stdio，提供 Ask/Allow once/YOLO 等权限模式
- 11+ IM 渠道桥接（飞书/Telegram/Discord/Slack/微信/QQ 等）与 token 门控移动 Web 镜像
- 内置 CodeMirror 6 编辑器、Git diff 审阅与 Imagine 图像/视频生成
- 自定义中继预设（OpenRouter、DeepSeek 等）与 15 种 UI 语言

## 适用场景

- 为本地 grok CLI 提供图形化会话与多项目管理
- 通过手机 IM 远程监控和操控桌面上的 agent
- 在桌面端审阅 agent 的代码修改并按文件接受/回退

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L28: > **About Grok App:** Grok App is an open-source desktop client and workbench for the local Grok Build CLI (`grok a
> L36: - ⚡ **Native Build Sessions** — Deep integration with `grok agent stdio` via the ACP protocol. Granular permission 

## 星数曲线

```mermaid
xychart-beta
    title "RongleCat/grok-app 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1559 --> 1584
    line [1561, 1562, 1565, 1563, 1566, 1567, 1569, 1572, 1574, 1573, 1574, 1575, 1574, 1573, 1574, 1575, 1573, 1575, 1578, 1581, 1582, 1581, 1582, 1580]
```

2026-11-26 1,561 → 2026-12-25 1,580（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ff03e52a33b9` · [字段定义](../../DATASET.md)*
