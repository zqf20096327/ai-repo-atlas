# magicapple123/ResumeForge

⭐ 493 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/magicapple123/ResumeForge) · [官网](https://magicapple123.github.io/ResumeForge-official/) · 个人维护 · 中文 README

**本地优先的 AI 简历工作台：求职全流程管理与防编造输出**

桌面端求职材料工作台，覆盖从 JD 解析、匹配分析、简历生成到投递跟踪、模拟面试与统计的流程。关键机制是事实与措辞分离：生成内容逐条比对 Profile 库，不一致触发防编造警告，含【待补】标记时阻止导出。三栏简历工作台直接渲染导出 PDF；提供浏览器版 Lite（IndexedDB + SQLite WASM）与 Windows/macOS 安装包，无账号、数据留在本机；AI 任务需自备 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事实台账机制：生成内容逐条比对 Profile 库并触发防编造警告
- 待补标记未填时列出具体位置并阻止导出
- 三栏工作台：排版参数、内容与导出 PDF 精确预览联动
- 批量匹配分析、AI 职位对比与文本/截图识别的网表单填充

## 适用场景

- 管理多个职位的投递进度与版本对应关系
- 生成简历时防止出现从未经历过的内容
- 批量分析多个 JD 与自身经历的匹配度
- 无账号、离线保存求职数据

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: **A local-first AI resume workbench: no account, no sign-in, and all data stays on your machine.**
> L58: A second problem matters more: **generative models polish wording and also fabricate.** The greatest risk in a resu
> L28: **ResumeForge Lite (browser edition):** <https://magicapple123.github.io/ResumeForge/> — a free, open-source, no-si

## 星数曲线

```mermaid
xychart-beta
    title "magicapple123/ResumeForge 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 459 --> 496
    line [462, 465, 466, 467, 468, 471, 472, 473, 474, 475, 476, 475, 476, 477, 478, 477, 479, 485, 493]
```

2026-12-02 462 → 2026-12-31 493（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `4e2013846def` · [字段定义](../../DATASET.md)*
