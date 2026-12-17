# kostja94/bricks

⭐ 190 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/kostja94/bricks) · [官网](https://alignify.co/products/bricks) · 个人维护

**给编码代理的组件契约层：按项目上下文构建 UI 组件**

Bricks 为编码代理提供一组 skill 入口（component-builder/inventory/auditor/cleanup），在代理写组件代码前提供组件职责、上下文、变体、交互状态与验证要求的契约描述，使其产出贴合既有产品代码库与设计系统的组件，而非孤立演示件。通过 npx skills add 安装，组件目录以 catalog/components.json 机器可读清单维护；不支持整页规划、整库清理或纯文案编辑，也不固定 React/Vue/CSS 组件包。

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

- 四个治理入口：构建、盘点、审计、清理组件
- 契约描述组件职责、上下文、变体与验证要求，不绑定技术栈
- catalog/components.json 提供机器可读组件清单，组件 ID 保持稳定
- 与 Pagina 分层协作：Pagina 管整页契约，Bricks 管单个组件

## 适用场景

- 让编码代理在既有设计系统内构建新组件
- 盘点仓库中页面与组件的映射关系并生成组件系统文档
- 识别语义重复组件并执行整合迁移
- 清理已确认弃用的组件及生成残留 UI

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Bricks gives coding agents implementation-aware contracts for building and maintaining interface components that bel
> L14: npx skills add kostja94/bricks --skill component-builder

## 星数曲线

```mermaid
xychart-beta
    title "kostja94/bricks 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-02", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 189 --> 195
    line [194, 193, 192, 191, 190, 190]
```

2026-11-18 194 → 2026-12-17 190（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fdfe5ec82932` · [字段定义](../../DATASET.md)*
