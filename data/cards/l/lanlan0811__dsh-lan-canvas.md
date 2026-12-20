# lanlan0811/dsh-lan-canvas

⭐ 7 · JavaScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/lanlan0811/dsh-lan-canvas) · [官网](https://lanlan0811.github.io/dsh-lan-canvas) · 个人维护 · 中文 README

**DeepSeek Harness 插件：AI 生成 HTML 原型的无限画布工作台**

以 DSH bundle 形式提供的画布设计插件，从 Tianshu-Canvas 移植而来：提供 9 个 dsh_canvas_* 工具与一个 dsh-canvas 技能，代理将 HTML 原型页面写入无限画布，用户在画布中浏览、元素选中批注、单页/总预览、PNG/ZIP 导出及 React/CSS/Tailwind 等规格导出。支持 11 套内置设计风格、从 HTML/CSS/URL 反抽取与 shadcn/AntD 主题导入的自定义设计系统，并提供设计契约、可访问性、视觉回归等审计能力。依赖 DeepSeek Harness 宿主与 Node.js ≥24.22.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个 Host 工具：写入/读取/编排/风格/检查/设计系统/审计/批注
- 内置 11 套设计风格，支持反抽取与 shadcn/AntD 主题导入自定义设计系统
- 画布内元素选中批注与多尺寸截图审计
- PNG/ZIP 及 React/Tailwind/shadcn/AntD、iOS/Android/小程序规格导出

## 适用场景

- 在 DeepSeek Harness 里用对话生成可交互的 HTML 原型
- 在画布上批注页面元素让代理返修
- 为原型统一锁定一套设计系统并做风格审计
- 把画布原型导出为 React/Tailwind 等工程规格

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: 这是一个把「无限画布 + 前端原型 + 设计风格 + 审计」搬进 DeepSeek Harness 主面板的 bundle：代理用 9 个 `dsh_canvas_*` 工具往画布上写页面，人在画布里浏览、批注、预览、导出，用输入区
> L26: - **无限画布**：极简单色画布外壳（UI 同步 Tianshu-Canvas 1.1.1）；React Flow 平移/缩放、页面节点、设备尺寸（desktop/tablet/mobile/free）、页面间连线、自动排布、由
> L37: - DeepSeek Harness（Desktop 或 Web），需要 Host 工具与 Web 客户端能力。

## 星数曲线

```mermaid
xychart-beta
    title "lanlan0811/dsh-lan-canvas 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 7, 7]
```

2026-12-03 3 → 2026-12-20 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c1f7661e7e05` · [字段定义](../../DATASET.md)*
