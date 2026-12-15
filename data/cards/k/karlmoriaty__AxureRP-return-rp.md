# karlmoriaty/AxureRP-return-rp

⭐ 59 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/karlmoriaty/AxureRP-return-rp) · [官网](https://karlmoriaty.github.io/AxureRP-return-rp/) · 个人维护 · 中文 README

**把截图/需求文档/RP源转成可编辑原生 Axure 原型的 AI 生成工具**

面向使用 Axure RP 9/11 的设计与产品人员：输入截图、简报、PRD 或 RP/1 源文件，经由截图描摹或文本编写流程生成 RP/1 设计源，编译为原生可编辑的 .rp 项目，同时提供浏览器预览与 HTML/CSS/JS 导出。提供 Studio 画布（人与 agent 均可分层编辑）、CLI 与 MCP server 三种入口；内置结构检查、浏览器交互验证与 Axure 保存/重开三层验收。原生 .rp 生成本地编译需要 Node.js 18+、Python 3.10+，以及可选的本地 Axure 与自存空白项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 输出原生 .rp 而非截图或 HTML，组件在 Axure 中仍可编辑
- RP/1 文本源文件支持分层查询、定向修改与版本化
- RP 9 与 RP 11 共用同一 CLI/MCP/Studio 管线，能力差距以显式诊断报告
- 提供 Studio 画布、CLI 与 MCP server 三种接入方式

## 适用场景

- 把设计稿截图转成可在 Axure 中继续编辑的原生原型
- 用文字简报/PRD 快速起草多页面交互流程并验证导航
- 以 RP/1 源文件形式对原型做版本化与局部迭代
- 通过 MCP 让 agent 在 Studio 画布上起草并验收原型

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L1: return_rp — AI drafts. Axure finishes. Turn a screenshot, brief, or RP/1 source into a native, editable Axure .rp.
> L37: 1. **Write intent as source.** Screenshots go through the tracing pipeline; briefs and PRDs become RP/1 directly. P

## 星数曲线

```mermaid
xychart-beta
    title "karlmoriaty/AxureRP-return-rp 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15"]
    y-axis "stars" 31 --> 61
    line [33, 48, 54, 56, 58, 59, 59]
```

2026-12-04 33 → 2026-12-15 59（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `083bf264b7e4` · [字段定义](../../DATASET.md)*
