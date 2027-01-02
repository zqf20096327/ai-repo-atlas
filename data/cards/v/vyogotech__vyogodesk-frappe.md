# vyogotech/vyogodesk-frappe

⭐ 16 · TypeScript · 推送 2026-12-27 · [GitHub](https://github.com/vyogotech/vyogodesk-frappe) · [官网](vyogo.tech) · 组织维护

**Frappe Desk 的 React 前端替代界面，含 AI 助手**

基于 React 19 + TypeScript + shadcn/ui 实现的 Frappe/ERPNext Desk 前端替代，动态读取 DocType 元数据渲染列表、表单、看板、甘特图、报表与仪表盘，并执行 Frappe Client Script 以保持 Desk 兼容。支持作为库被下游应用通过扩展 API 覆写 DocType、导航与品牌。提供可停靠的 AI 助手面板、A2UI v1.0 生成式 UI 组件与表单预填，测试中对 LLM 输出做确定性 mock。提供 Podman Compose 一键栈、GHCR 预构建镜像与 npm 包安装，要求 Node.js 22+ 与运行中的 Frappe 实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 元数据驱动的 Desk 视图：SmartForm/SmartList 多视图切换、向导表单、甘特与表格视图
- 可停靠 AI 助手（⌘J）与 Google A2UI v1.0 生成式 UI 组件及实时表单预填
- ExtensionHost 扩展机制：覆写 DocType、路由、命令与主题而无需 fork
- 支持 Frappe Client Script、权限/permlevel/v16 字段掩码强制

## 适用场景

- 为 ERPNext v16 提供替代的 React 操作界面
- 在其上构建带自有品牌与扩展的 Frappe 垂直应用
- 通过 AI 助手面板与生成式 UI 辅助表单填写

## 场景标签

 · 领域:企业应用/ERP 前端

## 证据(README 行号)

> L3: A modern, metadata-driven **React + shadcn/ui replacement for Frappe Desk** — usable both standalone and as an exten
> L76: - **Keyboard-First & AI-Ready:** Global `⌘K` Command Palette, retained workspace context across sidebar navigation,
> L115: **Prerequisites:** Node.js 22+ and a running Frappe instance (see Running Against a Live Bench).

## 星数曲线

```mermaid
xychart-beta
    title "vyogotech/vyogodesk-frappe 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-30", "2027-01-02"]
    y-axis "stars" 10 --> 17
    line [11, 13, 14, 15, 16, 16]
```

2026-12-10 11 → 2027-01-02 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e86872dd4ce9` · [字段定义](../../DATASET.md)*
