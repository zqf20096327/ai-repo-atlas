# karlmoriaty/AxureRP-return-rp

⭐ 58 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/karlmoriaty/AxureRP-return-rp) · [官网](https://karlmoriaty.github.io/AxureRP-return-rp/try/) · 个人维护 · 中文 README

**把截图/PRD/RP源转成可编辑 Axure 原型的 AI 工具**

return_rp 提供从设计输入到 Axure 原型的生成管线：截图经 tracing 管线、PRD/简报直接转为 RP/1 文本设计源，再编译为原生 .rp 工程，所有控件保持可编辑。提供 Studio 画布（人与 agent 共同编辑）、CLI、MCP server 与面向 Claude/ChatGPT/DeepSeek 的 Agent Skill。支持 RP 9 与 RP 11 双向同管线，输出含浏览器预览、HTML/CSS/JS 导出与结构/验收报告。运行需 Node.js 18+ 与 Python 3.10+；生成原生 .rp 需本地 Axure（可选）。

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

- 输出原生可编辑 .rp，支持 RP 9 / RP 11 同一管线与显式能力边界报告
- RP/1 文本设计源支持版本管理与按层修订
- 提供 Studio 画布、CLI、MCP server 与 Agent Skill 多种入口
- 三层验收：结构检查、浏览器交互、Axure 保存/重开

## 适用场景

- 把设计稿截图或 PRD 转成可在 Axure 中继续编辑的原型
- 通过 MCP 让 Claude/ChatGPT 等 agent 起草并分层修改原型
- 在交付前用浏览器预览与结构检查验证导航与状态

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L1: return_rp — AI drafts. Axure finishes. Turn a screenshot, brief, or RP/1 source into a native, editable Axure .rp.
> L20: |A screenshot, a brief, a PRD, or RP/1 source|A native `.rp`, a browser preview, HTML / CSS / JS export, and struct
> L125: |Node.js|18+|CLI, MCP, Studio and tests|

## 星数曲线

```mermaid
xychart-beta
    title "karlmoriaty/AxureRP-return-rp 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-19"]
    y-axis "stars" 31 --> 61
    line [33, 48, 54, 56, 58, 59, 59]
```

2026-12-04 33 → 2026-12-19 59（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8ab8c292062e` · [字段定义](../../DATASET.md)*
