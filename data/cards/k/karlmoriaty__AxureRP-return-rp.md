# karlmoriaty/AxureRP-return-rp

⭐ 56 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/karlmoriaty/AxureRP-return-rp) · [官网](https://karlmoriaty.github.io/AxureRP-return-rp/) · 个人维护

**把截图/需求文档/RP/1 源码编译成可编辑 Axure .rp 的生成器**

面向使用 Axure RP 的产品与设计人员的原型生成工具：将截图、需求简报、PRD 或 RP/1 文本源码编译为 Axure RP 9/11 原生 .rp 文件，同时输出浏览器预览与 HTML/CSS/JS 导出。核心机制是 RP/1 文本源文件（含页面、组件、变量、交互），配合 Studio 画布供人与 AI agent 按图层协作编辑，另提供三层验证（结构检查、浏览器交互、Axure 保存重开）。原生 .rp 生成需本地安装 Axure 与空白模板工程；仅使用 Studio/预览/代码导出则无需 Axure。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 截图/简报/PRD/RP/1 源码四种输入编译为原生 .rp
- RP 9 与 RP 11 共用同一 CLI/MCP/Studio 流水线，双向能力矩阵
- RP/1 文本源文件可版本化，按图层定向修改
- 三层验收：结构检查、浏览器交互断言、Axure 保存重开记录

## 适用场景

- 把产品需求文档或截图变成可继续编辑的 Axure 原型
- 让 agent 起草原型初稿后在画布上人工细化
- 在 RP 9 与 RP 11 之间保持同一设计源码兼容
- 交付前通过浏览器与 Axure 往返验证交互分支

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L13:  return_rp — an AI-native canvas that compiles to a native Axure project
> L43: 1. **Write intent as source.** Screenshots go through the tracing pipeline; briefs and PRDs become RP/1 directly. P
> L64: **AI drafts.** Author through RP/1 or commands; query layers and make targeted changes.

## 星数曲线

```mermaid
xychart-beta
    title "karlmoriaty/AxureRP-return-rp 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 31 --> 58
    line [33, 48, 54, 56, 56]
```

2026-12-04 33 → 2026-12-08 56（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `9851f99b3fc8` · [字段定义](../../DATASET.md)*
