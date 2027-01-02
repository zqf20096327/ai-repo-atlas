# lapplax/CyberDots

⭐ 4 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lapplax/CyberDots) · [官网](https://cyberdots.lapplax.com) · 个人维护 · 中文 README

**Next.js/React 赛博点阵设计系统与全栈模块化源码套件，内置 LingGo AI Agent 套件**

面向 Next.js App Router / React 项目的模块化源码分发套件：包含视觉令牌、点阵图表、后台控件等 UI 模块，以及 LingGo Agent 运行时内核、多租户服务端骨架与助手抽屉组件，共 27 个可分发模块由 registry.json 声明依赖与 managed/owned 归属边界。通过统一 CLI 或 MCP 服务器完成安装、同步、差异比对与 SHA-256 校验；业务工具按 read/write/destructive 三级风险控制执行，destructive 操作弹出人工确认卡片。需要 Node 22.19+ 与 Next.js 15+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27 个可分发模块按 managed/owned 受控边界组织，支持 SHA-256 校验同步与回退
- 业务工具按 read/write/destructive 三级风险执行，高危操作弹出人工确认卡片
- 提供 stdio MCP 服务器暴露 cyberdots_* 工具，支持 AI Agent 接入安装与升级
- 兼容 1.x LingGo Kit 入口与锁文件格式，存量宿主可平滑升级

## 适用场景

- 为 Next.js 项目接入点阵风格设计系统与后台控件
- 在业务系统中嵌入带多租户隔离的 AI 助手抽屉
- 通过 CLI 或 MCP 让 AI Agent 代为安装和同步模块

## 场景标签

 · 领域:前端开发/全栈源码套件

## 证据(README 行号)

> L1: # CyberDots（原 LingGo Kit · 赛博点阵设计系统 & 灵构 AI 助手套件）
> L5: 按 **UI（跨框架视觉令牌 `ui-tokens`、`CyberDotsMark`、`BrandDotLogo`、零依赖点阵图表 `ui-charts`、Mantine 壳层 `ui-base` 与后台控件 `ui-control
> L53: - **装配路线**：`starter-full`（全栈开箱：UI + Mantine 控件 + LingGo 抽屉与服务端）、`starter-lite`（零 Mantine 轻量设计系统：`ui-tokens` + `Cybe

## 星数曲线

```mermaid
xychart-beta
    title "lapplax/CyberDots 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-31 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `c005ac63ba7e` · [字段定义](../../DATASET.md)*
