# anhnx000/viet-nhu-nguoi

⭐ 151 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/anhnx000/viet-nhu-nguoi) · [官网](https://github.com/anhnx000/viet-nhu-nguoi#readme) · 个人维护

**让 AI 写出人味越南语文笔的 agent 技能**

一个安装到 Claude Code、Codex、Cursor、Gemini CLI、OpenCode 的技能包：按用户指令生成或改写越南语文本时去除模板化 AI 腔调，保留人名、数字、日期与否定词，并按称谓关系调整语气。支持直接修改 .pptx/.md 文件、将Teams/Outlook 格式文本写入剪贴板、把称谓规则写入 memory 或 CLAUDE.md。附带 Vietnamese Humanizer Benchmark（167 题）与 scan.py 检测脚本，MIT 许可。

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

- 针对 Claude Code/Codex/Cursor/Gemini CLI/OpenCode 的技能包，支持 plugin、git clone、npx skills add 三种安装方式
- 保留人名、数字、日期与否定词，按称谓角色（上级/平级/下级/客户）调整语气
- 附带 Vietnamese Humanizer Benchmark：167 道常规题、14 道隔离题、73 条触发测试
- scan.py 脚本对 .md/.txt/.pptx 按 0-100 打分并逐行列出 AI 腔调特征

## 适用场景

- 让 AI 代写的越南语邮件、消息、周报读起来像自己写的
- 批量修改 .pptx 幻灯片里的 AI 腔调标题与要点
- 检测一段越南语文本中有哪些模板化表达
- 评测不同模型写越南语的拟人程度

## 场景标签

`AI 写作` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Skill cho Claude Code, Codex, Cursor: nhờ AI viết tiếng Việt mà đọc lên vẫn ra giọng mình. Bỏ câu sáo, xưng hô đúng 
> L14: Mở Claude Code, Codex, Cursor, Gemini CLI hay OpenCode trên máy tính (bản web của Claude, ChatGPT không cài được), 

## 星数曲线

```mermaid
xychart-beta
    title "anhnx000/viet-nhu-nguoi 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 79 --> 157
    line [85, 86, 87, 88, 89, 93, 94, 95, 96, 98, 99, 103, 102, 124, 140, 142, 143, 144, 145, 146, 148, 151, 151]
```

2026-12-02 85 → 2026-12-31 151（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9a4a3967fb84` · [字段定义](../../DATASET.md)*
