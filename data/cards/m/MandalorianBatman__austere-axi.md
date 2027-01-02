# MandalorianBatman/austere-axi

⭐ 15 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/MandalorianBatman/austere-axi) · [官网](https://mandalorianbatman.github.io/austere-axi/) · 个人维护

**让开发者以网页标注方式审查 AI 编码 agent 输出的工具**

本地运行的审查工具：编码 agent 不再输出整页 HTML，而是写 OpenUI Lang（每行一条具名语句，数百 token），austere-axi 渲染成含表格、50 种图示、代码变更与决策表单的页面。审查者在浏览器开启 Annotate 点击具体元素留言，备注按语句名回传，agent 仅修改对应语句。本地审查无需账号，云协作/托管功能默认关闭；需 Node.js 22.18+ 与一个编码 agent。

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

- agent 写 OpenUI Lang 语句，备注按语句名定位、局部修补
- 50 种图示类型、代码变更块与决策表单组件
- Cards/Inbox 收集 agent 发起的待决事项
- 页面可导出单文件离线 HTML，支持 GitHub Action 于 PR 生成审查页

## 适用场景

- 审查 agent 给出的方案对比与架构决策
- 在浏览器里逐点批注 agent 的代码变更摘要
- 团队通过邀请链接多人批注同一审查页

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: **Review what your AI coding agent proposes on a page you can click, instead of in a wall of chat text.**
> L110: austere-axi is built on OpenUI, the open-source toolkit for interfaces that AI writes. OpenUI does the core work; 
> L117: What austere-axi adds: the local review server, the page you click to leave notes, and the commands that hand each

## 星数曲线

```mermaid
xychart-beta
    title "MandalorianBatman/austere-axi 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-24", "2027-01-02"]
    y-axis "stars" 9 --> 16
    line [10, 12, 13, 14, 15, 15]
```

2026-12-04 10 → 2027-01-02 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `91214801b16f` · [字段定义](../../DATASET.md)*
