# anhnx000/viet-nhu-nguoi

⭐ 140 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/anhnx000/viet-nhu-nguoi) · [官网](https://github.com/anhnx000/viet-nhu-nguoi#readme) · 个人维护

**让 Claude Code/Codex/Cursor 写出真人语气的越南语文案改写 skill**

面向 Claude Code、Codex、Cursor 等编码助手的越南语“去 AI 腔”改写 skill：按角色调整称谓、去除套话句式，保留用户提供的姓名、数字、日期与否定表述；可编辑 .md 与 .pptx 文件，提供 scan.py 检测脚本给 AI 腔打分（0-100）。附 Vietnamese Humanizer Benchmark（87 题+14 题保留题+73 条触发测试），通过 claude -p 或 codex exec 运行并用 Python 标准库脚本评分。MIT 许可，需 Claude Code 或 Codex CLI 复跑评测。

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

- 去除越南语 AI 写作套路（被动句、名词化、空动词、营销腔），保留姓名/数字/日期/否定
- 支持改写 .md、.txt 与 .pptx 文件内容
- 附 scan.py 检测脚本与 87 题 benchmark，可用 claude -p / codex exec 复现
- 可保存个人语体规则到 memory / CLAUDE.md / AGENTS.md

## 适用场景

- 让 AI 代写的越南语工作邮件读起来像自己写的
- 修正 AI 生成的越南语幻灯片与报告的腔调
- 评估不同模型写越南语的自然程度

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Skill cho Claude Code, Codex, Cursor: nhờ AI viết tiếng Việt mà đọc lên vẫn ra giọng mình. Bỏ câu sáo, xưng hô đúng 
> L151: Mỗi đề chạy qua `claude -p` hoặc `codex exec` trong một thư mục tạm chỉ có skill và file đầu vào. Script chấm `eva
> L175: Chạy lại trên máy mình (cần Claude Code hoặc Codex CLI):

## 星数曲线

```mermaid
xychart-beta
    title "anhnx000/viet-nhu-nguoi 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 72 --> 146
    line [78, 81, 82, 83, 85, 86, 87, 88, 89, 93, 94, 95, 96, 98, 99, 103, 102, 124, 140]
```

2026-11-23 78 → 2026-12-22 140（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `9d826cd42e2f` · [字段定义](../../DATASET.md)*
