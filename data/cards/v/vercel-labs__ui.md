# vercel-labs/ui

⭐ 9,262 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/vercel-labs/ui) · [官网](https://ui-sdk.dev) · 组织维护

**供 agent 生成与驱动 UI 的行为库（headless 组件 SDK）**

UI SDK 将键盘导航、焦点、选择、弹层、拖放及所需 ARIA 等交互行为封装在 @ui-sdk/core 中，通过适配器对接 React、Vue、Svelte、Solid、Web Components 与 Angular 六类框架；组件由 createPopup、createSelection、createTypeahead 等行为组合成 primitive，再用各框架的 createParts 渲染。面向开发 agent 的使用场景，提供可安装到 agent 的 ui-sdk 技能（skill），让 agent 自行编写组合代码。目前处于 beta，API 与行为可能变化，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 交互行为与 ARIA 封装于 @ui-sdk/core，六框架适配器（React/Vue/Svelte/Solid/Web Components/Angular）
- 行为组合成 primitive，再经 createParts 渲染到各框架
- 提供 npx skills 安装的 ui-sdk agent 技能
- 处于 beta，Apache 2.0 许可

## 适用场景

- 用行为组合方式构建可访问的自定义组件（如搜索框）
- 让编码 agent 生成符合 ARIA 交互规范的界面代码
- 同一组件逻辑跨多个前端框架复用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A library of behaviors for agents to build and drive the next generation of user interfaces.
> L21: Then give your agent the UI SDK skill:

## 星数曲线

```mermaid
xychart-beta
    title "vercel-labs/ui 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 7310 --> 9439
    line [7487, 7639, 7780, 7874, 8006, 8161, 8301, 8460, 8587, 8643, 8690, 8751, 8852, 8912, 8957, 8986, 9004, 9043, 9060, 9106, 9136, 9150, 9171, 9195, 9212, 9238, 9262]
```

2026-11-26 7,487 → 2026-12-25 9,262（+1,775）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `bbcf8a0fbd4e` · [字段定义](../../DATASET.md)*
