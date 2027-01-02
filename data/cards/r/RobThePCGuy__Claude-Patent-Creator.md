# RobThePCGuy/Claude-Patent-Creator

⭐ 231 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/RobThePCGuy/Claude-Patent-Creator) · [官网](https://github.com/RobThePCGuy/Claude-Patent-Creator) · 个人维护

**为 Claude Code 提供专利检索、起草与合规检查的系统**

面向发明人与专利从业者的 AI 专利工具：通过 MCP Server 与 Claude Code 插件接入，用混合 RAG 检索 MPEP 规则手册及专利法规并附引文；可检索全球 1 亿+专利做现有技术搜索（SerpApi/EPO/BigQuery 可选），对权利要求做 35 USC 112 等形式检查并报告跳过项，从描述生成附图与可送审的申请草案（支持美国与欧洲申请）。输出定位为供注册专利代理人审阅的草稿，不提供法律意见、不代为提交。另提供 Mac/Windows 免终端桌面应用 Patent Creator Studio。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- MPEP/USC/CFR 规则检索，返回带出处的规则条文
- 1 亿+专利的现有技术检索（SerpApi/EPO OPS/BigQuery 可选）
- 自动化 35 USC 112 合规检查并声明未运行的检查项
- 从描述生成专利风格附图（依赖可选安装的 Graphviz）

## 适用场景

- 提交申请前检索是否存在相近的现有技术
- 用自然语言查询专利规则并获取带引文的答案
- 在付费咨询律师前生成可审阅的申请草稿
- 从发明描述生成专利附图与流程图

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: **An AI-powered patent creation and analysis system for Claude Code.**
> L19: - **Ask patent-rule questions in plain English.** "Do my claims have to be numbered?" "How long can the abstract be
> L21: - **Get your draft checked before a human ever bills you an hour.** The tool reads your claims and application the 

## 星数曲线

```mermaid
xychart-beta
    title "RobThePCGuy/Claude-Patent-Creator 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-31", "2027-01-02"]
    y-axis "stars" 214 --> 232
    line [215, 216, 217, 218, 219, 221, 222, 227, 229, 230, 231, 231]
```

2026-11-25 215 → 2027-01-02 231（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5d6abf339352` · [字段定义](../../DATASET.md)*
