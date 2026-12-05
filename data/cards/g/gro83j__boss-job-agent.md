# gro83j/boss-job-agent

⭐ 3 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/gro83j/boss-job-agent) · 个人维护 · 中文 README

**面向中国求职者的 Boss直聘筛选投递 AI Agent**

以 Skill、MCP Server（16 个工具）和 CLI 三种形态运行，对接 Claude Code、Cursor、Codex、DSH 等宿主。工作流覆盖处境诊断、实时岗位采集、简历感知打分、单文件 HTML 报告、可控自动打招呼与 HR 聊天辅助；通过本机 Chrome/Edge 采集数据，零第三方依赖、纯本地存储，内置每日配额、随机间隔、验证码熔断与敏感议题人工接管机制。默认写操作只预演，需显式确认执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套零依赖核心同时提供 Skill、MCP Server 与 CLI
- 真实 Chrome/Edge 采集岗位，输出双击可开的单文件 report.html
- 自动打招呼带每日上限、8–15 秒间隔与验证码熔断
- AI 辅助 HR 沟通按三类分流并强制敏感议题人工接管

## 适用场景

- 求职前对比目标岗位的真实薪资与门槛行情
- 按简历匹配度筛选每日新增岗位并生成报告
- 批量打招呼投递时控制频率与避免重复
- 辅助阅读和回复 Boss 直聘收件箱消息

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: 面向中国求职者的 Boss 直聘全流程开源 AI Agent——原生支持 **Claude Code / Cursor / Codex / DSH**，也可独立作为 CLI 使用。
> L15: - **筛岗 + 简历对齐 + 交互式网页报告**：偏好访谈 + 本地 `resume.md` / `qa.json` → 真实 Chrome/Edge 每日增量采集 → 硬筛 + 简历感知打分 + 定制开场白 → 输出双击可打开
> L16: - **可控自动打招呼 + AI 辅助跟 HR 沟通（默认预演，显式开启）**：支持按评分阈值或确认清单批量打招呼，以及读取 Boss 聊天收件箱由 AI 辅助回复；内置**每日上限、8–15 秒随机长间隔、防重复投递、验证码熔断

## 星数曲线

```mermaid
xychart-beta
    title "gro83j/boss-job-agent 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `dd55781b8748` · [字段定义](../../DATASET.md)*
