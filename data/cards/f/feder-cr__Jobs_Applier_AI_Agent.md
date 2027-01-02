# feder-cr/Jobs_Applier_AI_Agent

⭐ 32,987 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/feder-cr/Jobs_Applier_AI_Agent) · [官网](https://aihawk.app) · 个人维护

**求职者用：AI 匹配职位并代填申请表，人工确认后发送**

AIHawk 是一个求职申请自动化工具：用户上传简历后，它展示开放职位及匹配度，自动填写各公司的申请表（简历未覆盖的问题会向用户询问），用户审阅修改后逐个或批量确认发送，并回传公司网站的提交确认。提供浏览器版（aihawk.app）、终端安装脚本及 MCP server 接入方式。核心求职服务通过 Tsenta 的 API 提供，不在本仓库内；本仓库为 Rust 编写的开源客户端，MIT 许可。计费为按次付费，前 25 次申请免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动填写职位申请表并回传提交确认状态
- 支持逐个或批量确认发送，未确认不提交
- 可作为 MCP server 接入 Claude/ChatGPT/Codex/Cursor
- Rust 编写，MIT 开源；核心服务经 API 调用

## 适用场景

- 批量浏览匹配职位并让 AI 预填申请表
- 让 AI 评估职位与简历契合度并调整答案
- 作为 MCP 工具在 Claude/Cursor 中管理求职申请

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  The AI job application bot. It finds matching jobs for you and auto-applies to them. You check them and then press 
> L28: 2. **Pick the jobs you like.** AIHawk fills in each company's application form for you. If your resume doesn't answ
> L77: AIHawk is written in Rust, and it is open source under the MIT license. The service that finds the jobs and sends t

## 星数曲线

```mermaid
xychart-beta
    title "feder-cr/Jobs_Applier_AI_Agent 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 32690 --> 33014
    line [32717, 32730, 32745, 32751, 32759, 32769, 32798, 32816, 32825, 32838, 32842, 32854, 32862, 32875, 32889, 32893, 32899, 32913, 32929, 32938, 32950, 32952, 32957, 32982, 32987, 32987]
```

2026-12-03 32,717 → 2027-01-02 32,987（+270）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a1bc032a39c5` · [字段定义](../../DATASET.md)*
