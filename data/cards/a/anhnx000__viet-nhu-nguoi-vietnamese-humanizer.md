# anhnx000/viet-nhu-nguoi-vietnamese-humanizer

⭐ 152 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/anhnx000/viet-nhu-nguoi-vietnamese-humanizer) · [官网](https://github.com/anhnx000/viet-nhu-nguoi-vietnamese-humanizer#readme) · 个人维护

**让 AI 写出自然越南语人声语气的 Claude Code 技能**

面向 Claude Code、Codex、Cursor 等 coding agent 的越南语改写技能：去除 AI 腔的套话句式、按身份调整称谓、改写邮件/幻灯片/工作消息等文本，同时保留用户提供的姓名、数字、日期与否定表述。技能通过安装脚本或 npx 装入 agent 的 skills 目录，按用户措辞自动切换改写/点评模式；附带 Vietnamese Humanizer Benchmark（269 题）与 scan.py 评分脚本，可量化改写前后文本的模式化程度。MIT 许可。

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

- 支持 Claude Code / Codex / Cursor / Gemini CLI / OpenCode 多个 agent 平台安装
- 附带 269 题的 Vietnamese Humanizer Benchmark，含 38 题保留题与 73 条自动触发测试
- scan.py 脚本仅用 Python 标准库对 .md/.txt/.pptx 打分并逐行定位套话
- 称谓规则可写入 CLAUDE.md/AGENTS.md 或存为 Markdown 语料文件复用

## 适用场景

- 写越南语工作邮件或汇报幻灯片时去掉 AI 腔
- 用 Teams/Outlook 消息体例向越南语同事汇报任务状态
- 评测各模型生成越南语的自然度与事实保真度

## 场景标签

`AI 写作` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Skill cho Claude Code, Codex, Cursor: nhờ AI viết tiếng Việt mà đọc lên vẫn ra giọng mình. Bỏ câu sáo, xưng hô đúng 
> L14: Mở Claude Code, Codex, Cursor, Gemini CLI hay OpenCode trên máy tính (bản web của Claude, ChatGPT không cài được), 
> L166: Repo kèm một bộ đề để đo trợ lý AI viết tiếng Việt theo hai ý: bài viết ra có đọc như người Việt viết không, và tê


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `355514d96498` · [字段定义](../../DATASET.md)*
