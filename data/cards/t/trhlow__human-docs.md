# trhlow/human-docs

⭐ 3 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/trhlow/human-docs) · 个人维护

**让 AI agent 写出人味越南语文本并按规范排 Word 文档的技能包**

为 Claude Code、Codex、Cursor 等 coding agent 提供两个技能：humanize-writing 通过内容具体性与 A–E 组规则及 check.py 扫描器去除聊天机器人式文风，缺数据源时要求留空而非编造；docx-layout 用 python-docx 按 thesis/report/guide/admin 四套格式生成 Word 文件，admin 格式参数逐条引自越南第 30/2020/NĐ-CP 号议定附录 I，配套 check_docx.py 检查颜色、手打编号、表格断行、页边距，并导出 PDF 逐页目检。通过插件市场或 npx skills 安装，运行需 Python 3 与 python-docx。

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

- 两个技能：humanize-writing（文风规则+check.py 扫描）与 docx-layout（Word 排版+check_docx.py 检查）
- 四套文档格式，admin 参数逐条引自第 30/2020/NĐ-CP 号议定附录 I 并标注条款号
- 支持 Claude Code 插件市场、npx skills 多 agent 安装及 claude.ai Skills 上传
- 不编造原则：缺失的数字、来源、文号须询问或留空

## 适用场景

- 让 agent 帮我写不带 AI 腔的越南语论文和报告章节
- 按接收单位的模板或第 30/2020 号议定格式生成公文
- 自动检查 Word 文件的字体、编号、表格换行等排版问题

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: human-docs là bộ skill cho AI agent viết tài liệu tiếng Việt: viết văn như người viết, không mang giọng chatbot, và 
> L7: Bạn nhờ agent viết một đoạn giới thiệu, sửa một chương đồ án hay soạn một công văn. Agent thấy việc này khớp mô tả c
> L144: Install in Claude Code with `/plugin marketplace add trhlow/human-docs`, then `/plugin install human-docs@human-do

## 星数曲线

```mermaid
xychart-beta
    title "trhlow/human-docs 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `f69b082b66ec` · [字段定义](../../DATASET.md)*
