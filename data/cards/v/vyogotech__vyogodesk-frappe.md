# vyogotech/vyogodesk-frappe

⭐ 15 · TypeScript · 推送 2026-12-15 · [GitHub](https://github.com/vyogotech/vyogodesk-frappe) · [官网](vyogo.tech) · 组织维护

**React 版 Frappe Desk 界面替代品，可扩展构建 ERP 应用**

基于 React 19 + TypeScript + shadcn/ui 的 Frappe Desk 前端替代实现，动态读取 Frappe DocType 元数据、v16 侧边栏、仪表盘与脚本报表，提供列表/看板/日历视图、报表运行器、打印预览与系统健康报告。以库形式供下游 Vite + Tailwind 项目通过 ExtensionHost 覆盖 DocType、导航与品牌；支持 Podman 容器部署与 cookie 会话/SSO。内含可切换停靠的 AI 助手面板（⌘J）。需连接运行中的 Frappe 实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 元数据驱动的 Desk 视图：SmartForm/SmartList/看板/日历/ReportRunner
- ExtensionHost 扩展平台可覆盖 DocType、路由、按钮与品牌而不改核心
- 运行 Frappe Client Script 记录与 Desk 运行时 API（frappe.call 等）
- 可切换/停靠的 AI 助手面板（hidden/panel/sidebar/floating）

## 适用场景

- 替换 ERPNext 默认 Desk 界面
- 基于 Frappe 数据构建带自有品牌的垂直应用
- 通过命令面板与 AI 助手面板操作后台数据

## 场景标签

 · 领域:ERP/企业管理软件前端

## 证据(README 行号)

> L3: A modern, metadata-driven **React + shadcn/ui replacement for Frappe Desk** — usable both standalone and as an exten
> L53: - **Metadata-Driven Desk Views:** `SmartForm` (with Desk-parity child-table column & `GridView` width resolution an
> L56: - **Keyboard-First & AI-Ready:** Global `⌘K` Command Palette, retained workspace context across sidebar navigation,

## 星数曲线

```mermaid
xychart-beta
    title "vyogotech/vyogodesk-frappe 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-25"]
    y-axis "stars" 10 --> 16
    line [11, 13, 14, 15, 15]
```

2026-12-10 11 → 2026-12-25 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `df9255c1ac61` · [字段定义](../../DATASET.md)*
