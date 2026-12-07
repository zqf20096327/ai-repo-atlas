# karlmoriaty/AxureRP-return-rp

⭐ 56 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/karlmoriaty/AxureRP-return-rp) · [官网](https://karlmoriaty.github.io/AxureRP-return-rp/) · 个人维护 · 中文 README

**给设计师/产品经理的 AI 原型生成器：产出可编辑的 Axure .rp 文件**

围绕 Axure RP 9/11 的原型生成工具链：截图（经描摹管线）、需求简报、PRD 或 RP/1 文本源码可编译为原生 .rp 文件、浏览器预览与 HTML/CSS/JS 导出。RP/1 文本文件承载页面、组件、变量与交互，支持版本管理与分层修改。提供 Studio 画布（人与 agent 均可编辑）、CLI 与 MCP 服务器三种入口，交付前分三层验证：结构检查、浏览器交互、Axure 保存/重开回环。原生生成需本地安装 Axure 与自存的空白工程；RP 9 与 RP 11 有已登记的能力差异，触界时报显式诊断。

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

- 截图/简报/PRD/RP/1 源码生成原生可编辑 .rp（默认 RP 11，target=9 切换）
- Studio 画布支持人与 agent 分层编辑，RP/1 文本源可版本化
- CLI、MCP 服务器与 Studio 三种入口共用同一条管线
- 三层交付验证：结构检查、浏览器交互、Axure 保存/重开

## 适用场景

- 把现有界面截图还原为可继续编辑的 Axure 工程
- 产品经理用需求简报让 agent 起草原型，再手动微调后交付
- 团队用 RP/1 文本源对原型做版本管理
- 对生成的原型做浏览器交互与结构校验后再进入 Axure

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L13:  return_rp — an AI-native canvas that compiles to a native Axure project
> L22: |A screenshot, a brief, a PRD, or RP/1 source|A native `.rp`, a browser preview, HTML / CSS / JS export, and struct
> L43: 1. **Write intent as source.** Screenshots go through the tracing pipeline; briefs and PRDs become RP/1 directly. P

## 星数曲线

```mermaid
xychart-beta
    title "karlmoriaty/AxureRP-return-rp 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 31 --> 58
    line [33, 48, 54, 56]
```

2026-12-04 33 → 2026-12-07 56（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `3849c71f5336` · [字段定义](../../DATASET.md)*
