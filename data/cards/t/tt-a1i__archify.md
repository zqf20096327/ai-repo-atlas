# tt-a1i/archify

⭐ 107,000 · JavaScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/tt-a1i/archify) · [官网](https://archify.si) · 个人维护 · 中文 README

**让编码代理把想法/代码库变成交互式图表与单页答案的 Agent Skill**

Archify 是一个安装到 AI 编码代理中的 Skill：用户向代理描述想法、问题或仓库，由代理生成可交互探索的单文件 HTML，覆盖 10 种图表类型、4 种风格的单页答案（Explainer）、架构诊断与 1080p 故事视频导出。架构诊断读取仓库并报告依赖环、耦合模块、复杂度热点与层级规则违反，支持 JS/TS、Python、Java、Go、Rust、C/C++。输出为自包含 HTML，查看无需安装 Archify。可在全局规则文件中配置 Explainer 触发模式（offer/on-demand/proactive/always-on）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 22,84 位贡献者
- 涨星:近 1 天 **+571**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800

## 能力要点

- 10 种图表类型与结论优先的单页 Explainer 答案（声明带编号来源引用）
- Architecture Diagnosis 读取仓库，输出依赖环、耦合与热点并附修复任务
- Story 模式导出 1080p/60fps 的 WebM 或 MP4 视频，PR/MR 变更标注在图上
- 输出为自包含 HTML，支持 PNG/WebP/JPG 导出与打印 PDF

## 适用场景

- 让代理读取仓库生成有来源依据的架构图
- 向代理提问技术问题并获得图文单页解答
- 诊断代码库的依赖循环与耦合热点
- 把 PR 变更以图解视频或图上标注讲给团队

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9:  Start with an idea, a question, or a plan. Describe it to your AI agent, and Archify turns it into an interactive H
> L28:  Works with Claude Code, Codex, Cursor, OpenCode, and GitHub Copilot
> L138: **Architecture Diagnosis** reads a repository and shows how it actually hangs together: dependency cycles, tightly

## 星数曲线

```mermaid
xychart-beta
    title "tt-a1i/archify 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 94779 --> 108111
    line [95890, 96197, 96419, 96726, 97158, 97463, 97722, 98025, 98299, 98560, 98767, 99124, 99898, 100540, 100945, 101200, 101424, 101864, 102339, 102851, 103359, 103644, 104469, 105618, 107000, 107000]
```

2026-11-12 95,890 → 2026-12-11 107,000（+11,110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `51a5e51edfea` · [字段定义](../../DATASET.md)*
