# Copyleaks/ng-web-report

⭐ 22 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Copyleaks/ng-web-report) · [官网](https://copyleaks.com) · 组织维护

**Angular 组件库：在应用内渲染查重与 AI 检测报告**

Copyleaks 官方发布的 Angular 模块，用于在其应用中嵌入查重与 AI 检测结果的展示报告。开发者配置三个数据端点（抓取版本、完整结果、单条结果），引入一个组件即可渲染报告，支持一对一比对、一对多来源列表、AI 句子高亮、写作反馈、实时结果流式更新与 URL 状态保持。检测能力来自 Copyleaks API（需自备 API key），本仓库提供的是报告 UI 层。提供 npm 安装与 Angular 13/19/21 三个版本线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种布局：One-to-One、One-to-Many、AI-only、Writing-Feedback，含桌面/移动变体
- 通过配置三个端点 URL 接入自有后端并渲染报告
- AI 检测结果高亮与可解释性说明展示、实时结果流式推送
- 自定义插槽：动作栏、标签页、结果列表可注入或替换

## 适用场景

- 在教育或企业应用中向用户展示文本原创性与 AI 检测报告
- 将 Copyleaks 扫描结果嵌入自有 Angular 前端并自定义 UI
- 实现扫描进行中逐条推送结果的实时报告页

## 场景标签

 · 领域:内容原创性检测/前端组件

## 证据(README 行号)

> L3: # Copyleaks Web Report for Angular
> L25: Stop building a plagiarism/AI report UI from scratch. **`@copyleaks/ng-web-report`** is a battle-tested Angular mod

## 星数曲线

```mermaid
xychart-beta
    title "Copyleaks/ng-web-report 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-26 22 → 2026-12-25 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `250d43126003` · [字段定义](../../DATASET.md)*
