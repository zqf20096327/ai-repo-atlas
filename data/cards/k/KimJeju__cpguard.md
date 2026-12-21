# KimJeju/cpguard

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/KimJeju/cpguard) · 个人维护 · 中文 README

**给安全评估人员的离线污点分析 SAST 与人工复核工作台**

基于代码属性图（CPG）做跨函数、跨文件的污点传播分析，覆盖 10 种语言、72 条污点规则与 59 条模式规则；在 Web 工作台中对每条发现人工判定确认/误报，判定结果直接生成评估报告、整改指南、xlsx 发现表与 SARIF 2.1.0。规则经 CWE 映射到 OWASP、韩国 MOIS 等清单，扫描一次即可换标准导出。分析与报告全部本地运行；LLM triage 与 OSV 漏洞查询默认关闭、需手动开启。提供 Windows 安装包与 CLI/CI 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPG 上的过程间污点分析，10 种语言 72 条污点规则
- 复核工作台：键盘判定、批量裁决、跨扫描裁决沿用
- 按选定标准（OWASP/MOIS 等）生成 PDF/Word/xlsx/SARIF 交付物
- MCP server 让 AI agent 获取发现并用 probe/oracle 做运行时验证

## 适用场景

- 对交付项目做安全评估并产出客户要求的报告格式
- 在复核工作台批量排除误报后出具评估结论
- 在 CI 中扫描并按严重级别门禁阻断构建
- 让 Claude Code/Cursor 通过 MCP 验证发现的可利用性

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Open-source SAST that takes you from source code to a finished assessment report
> L33: - **Nothing leaves the machine.** Analysis and report generation run locally. Only LLM triage
> L146: - **AI panel.** Ask an LLM about the selected finding with its rule, flow and surrounding code
> L229: AI coding agents (Claude Code, Cursor and others) can use CPGuard as a tool. They get the

## 星数曲线

```mermaid
xychart-beta
    title "KimJeju/cpguard 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-21"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-22 24 → 2026-12-21 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `307ba0b5e72b` · [字段定义](../../DATASET.md)*
