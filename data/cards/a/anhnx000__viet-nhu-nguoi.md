# anhnx000/viet-nhu-nguoi

⭐ 82 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/anhnx000/viet-nhu-nguoi) · [官网](https://github.com/anhnx000/viet-nhu-nguoi#readme) · 个人维护

**让 AI 写出自然越南语文案的 Claude Code/Codex/Cursor 技能**

一个面向编码代理的越南语人味化（humanizer）技能包，通过 SKILL.md 指令安装在 Claude Code、Codex、Cursor、Gemini CLI、OpenCode 中，让 AI 撰写/改写越南语邮件、消息、长文与 .pptx 幻灯片时去除 AI 腔：调整称谓与语气、保留姓名、数字、日期与否定词，并附带 scan.py 扫描脚本与 76 题的 Vietnamese Humanizer Benchmark，可在本机用 claude -p 或 codex exec 复现评分。MIT 许可，要求副本保留署名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 改写 AI 腔越南语文本，保留姓名、数字、日期与否定
- 可直接编辑 .pptx 的标题、要点与演讲备注
- 附 76 题基准与 scan.py 检测脚本，仅用 Python 标准库
- 支持 Claude Code 插件市场、git clone、npx skills 多种安装方式

## 适用场景

- 写或改写要发给领导/客户的越南语邮件，去掉 AI 腔
- 修改 PPTX 报告标题和要点使其像人写的
- 用扫描脚本逐行指出文本中的 AI 痕迹
- 在本机复现基准评测对比有无技能的效果

## 场景标签

`AI 写作` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Skill cho Claude Code, Codex, Cursor: nhờ AI viết tiếng Việt mà đọc lên vẫn ra giọng mình. Bỏ câu sáo, xưng hô đúng 
> L144: Repo kèm một bộ đề để đo trợ lý AI viết tiếng Việt theo hai ý: bài viết ra có đọc như người Việt viết không, và tê

## 星数曲线

```mermaid
xychart-beta
    title "anhnx000/viet-nhu-nguoi 星数(近 13 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 1 --> 89
    line [8, 44, 59, 68, 70, 72, 75, 76, 77, 78, 81, 82, 82]
```

2026-11-11 8 → 2026-11-29 82（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6dadd334f275` · [字段定义](../../DATASET.md)*
