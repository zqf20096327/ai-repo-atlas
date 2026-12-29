# anhnx000/viet-nhu-nguoi

⭐ 148 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/anhnx000/viet-nhu-nguoi) · [官网](https://github.com/anhnx000/viet-nhu-nguoi#readme) · 个人维护

**让 AI 写出越南语自然文风的 Claude Code/Codex/Cursor 技能**

一个安装到 Claude Code、Codex、Cursor、Gemini CLI、OpenCode 等编码助手上的技能（SKILL.md），用于改写带有机器腔的越南语文本：去除套话句式、按身份调整称呼，并保留用户给的名字、数字、日期和否定表述。可对 .md/.txt/.pptx 文件直接修改，附带 scan.py 脚本按表面特征打 0-100 分。仓库内置 Vietnamese Humanizer Benchmark（89 题，含隔离题与触发判断题），用 claude -p 或 codex exec 运行并评分。MIT 许可，要求副本保留来源标注。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 改写 AI 腔越南语文本并保留姓名、数字、日期与否定原样
- 支持直接修改 .pptx 幻灯片与邮件、Facebook 帖子等文本
- 附 Vietnamese Humanizer Benchmark（89 题）与 Python 评分脚本
- 可把称呼规则写入项目 memory、CLAUDE.md、AGENTS.md 供跨会话复用

## 适用场景

- 用 AI 起草但需要读起来像本人写的越南语邮件和汇报
- 批量把 AI 生成的越南语 PPT/长文改掉机器腔
- 测试不同模型用越南语写人味文本的实际水平

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Skill cho Claude Code, Codex, Cursor: nhờ AI viết tiếng Việt mà đọc lên vẫn ra giọng mình. Bỏ câu sáo, xưng hô đúng 
> L14: Mở Claude Code, Codex, Cursor, Gemini CLI hay OpenCode trên máy tính (bản web của Claude, ChatGPT không cài được), 
> L144: Repo kèm một bộ đề để đo trợ lý AI viết tiếng Việt theo hai ý: bài viết ra có đọc như người Việt viết không, và tê

## 星数曲线

```mermaid
xychart-beta
    title "anhnx000/viet-nhu-nguoi 星数(近 23 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 77 --> 154
    line [83, 85, 86, 87, 88, 89, 93, 94, 95, 96, 98, 99, 103, 102, 124, 140, 142, 143, 144, 145, 146, 148, 148]
```

2026-11-30 83 → 2026-12-29 148（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bd0f2cb46759` · [字段定义](../../DATASET.md)*
