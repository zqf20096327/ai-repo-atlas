# wzc520pyfm/open-intelligent-ui

⭐ 2,327 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/wzc520pyfm/open-intelligent-ui) · [官网](https://open-intelligent-ui.pages.dev) · 个人维护 · 中文 README

**无组件目录的生成式 UI 框架：模型按 UI SDK 与 DESIGN.md 写页面**

前端库与工具链：模型输出 IUI 标记语言，渲染器将流式标记转为实时界面；UI SDK 提供 55 个控件的行为，模型用布局、SVG 与 CSS 决定外观；DESIGN.md 中的设计 token 转为 CSS 变量并注入系统提示，换文件即换主题。提供 checkMarkup/repairMessage 的服务端校验与修复回路，支持 React/Vue/Svelte/Solid/Web 五种渲染器。需 Node 22+ 与 pnpm 运行 Playground，实际生成需接入 LLM API key。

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

- 模型生成 IUI 标记，五种框架渲染器共享同一提示与标记
- DESIGN.md token 转 CSS 变量，随包提供 4 个设计主题
- 服务端 checkMarkup/repairMessage 校验与修复回路
- UI SDK 提供 55 个控件入口、367 个部件，按名懒加载

## 适用场景

- 让 LLM agent 在产品内实时生成可交互的仪表盘与工作台界面
- 按自有设计系统约束模型产出的界面风格
- 构建读写型 agent 界面，通过工具调用直接读写数据

## 场景标签

`Agent 框架` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L11: Intelligent Generative UI without a component catalog — the model builds pages on UI SDK and DESIGN.md.
> L15: The model writes MDX-like markup; the renderer turns that stream into a live interface. UI SDK gives the behavior o
> L102: Coding agents: copy `skills/integrate/SKILL.md` and read `llms.txt`. The chat model that *writes* interfaces shoul

## 星数曲线

```mermaid
xychart-beta
    title "wzc520pyfm/open-intelligent-ui 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 34 --> 2535
    line [242, 304, 355, 403, 472, 587, 621, 635, 646, 664, 674, 687, 714, 733, 742, 759, 778, 790, 999, 1455, 1533, 1584, 1616, 1651, 1764, 2327, 2327]
```

2026-12-04 242 → 2027-01-02 2,327（+2,085）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6e8fc13c7f5d` · [字段定义](../../DATASET.md)*
