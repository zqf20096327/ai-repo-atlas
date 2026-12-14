# yile2020/fastapi-react-admin

⭐ 266 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/yile2020/fastapi-react-admin) · [官网](https://fra.wubunan.com) · 组织维护 · 中文 README

**FastAPI+React 19 中后台单体仓库基座：权限/审批/文件开箱即用**

一个把新系统通用部分（登录、RBAC 与行级数据权限、审批流、文件存储、通知、定时任务、审计）预置好的 admin 基座，后端 FastAPI + Celery，前端 React 19 + shadcn/ui，web、Electron 桌面与 Expo 移动端同仓（pnpm+turbo）。面向在此基座上直接写业务逻辑的开发团队。AI 相关：能力经 MCP 暴露给外部 agent hub（委托 JWT 以登录用户身份调用、写操作需网页确认并审计）、审批流中的 AI 预审/表单填写，以及 50+ 面向编码助手的 CLAUDE.md/AGENTS.md 规则文件。要求 Node ≥22.13、Python ≥3.11、uv 与 Docker；移动端尚未发布签名 APK、无 iOS 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 菜单/按钮之外的行级数据权限（按角色限定可见数据行）
- Feishu 风格审批流设计器，含或签/会签/加签/超时处理
- MCP 接入以登录用户身份委托调用，写操作预览+网页确认+审计
- OpenAPI 生成前后端契约 + 1,600+ 真实数据库/浏览器测试

## 适用场景

- 新中后台系统直接在基座上写业务逻辑
- 让外部 AI agent 以受控权限代用户操作系统功能
- 审批流中引入 AI 预审与表单自动填写

## 场景标签

 · 领域:企业应用开发/中后台框架

## 证据(README 行号)

> L7: **A batteries-included admin foundation · FastAPI + React 19 + shadcn/ui**
> L64: - **A backend inside the AI ecosystem** — Python + FastAPI; capabilities are exposed over MCP to an external agent 
> L71: - **MCP access that can't overreach** — an external agent hub (Yuxi, LibreChat, Claude Desktop…) calls tools as the

## 星数曲线

```mermaid
xychart-beta
    title "yile2020/fastapi-react-admin 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14"]
    y-axis "stars" 233 --> 269
    line [236, 237, 257, 262, 263, 264, 263, 265, 266, 266]
```

2026-11-20 236 → 2026-12-14 266（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `02e1768fd779` · [字段定义](../../DATASET.md)*
