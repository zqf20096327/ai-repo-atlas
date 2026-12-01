# tahiryildiz/insanca

⭐ 80 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/tahiryildiz/insanca) · 个人维护

**清除土耳其语文本中 AI 写作痕迹的 agent skill**

以 agent skill 形式提供的土耳其语文本改写工具：用 56 条 AI 写作模式（节奏、词汇、翻译腔、语气、格式、可信度六类）诊断文本，再用从真实土耳其语散文中提取的 17 条行文规则重写。附带一个仅依赖 Python 标准库的测量脚本，统计句子长度多样性、破折号与分号数量、三联结构等指标，并预测文本类型与领域；无 Python 时由 skill 手动执行测量。纯 Markdown 构成，可在支持 skill 的环境（Claude Code、OpenCode、Codex 等）中运行。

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

- 56 条 AI 写作模式分六类诊断（节奏/词汇/翻译腔/语气/格式/可信度）
- 17 条基于真实土耳其语散文的行文规则用于重写
- 测量脚本仅依赖 Python 标准库，离线运行，输出 Ateşman 可读性分数
- 纯 Markdown 实现，兼容支持 skill 的多种环境

## 适用场景

- 改写 ChatGPT 生成的土耳其语文章，使其读起来像人写的
- 检查文本的句子节奏、长破折号、三联等结构指标
- 清理面向土耳其语读者的营销或博客文案中的 AI 痕迹

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: İnsanca bu sorunu çözmek için var. Bir agent skill'i olarak metni alıyor, yapay zeka kokusunu tek tek teşhis ediyor 
> L130: İnsanlar bir metnin yapay zeka yazması olup olmadığını hissederek pek bilemiyor; araştırmalarda isabet oranı yazı 

## 星数曲线

```mermaid
xychart-beta
    title "tahiryildiz/insanca 星数(近 15 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 24 --> 85
    line [29, 30, 31, 29, 31, 42, 64, 68, 70, 72, 73, 75, 77, 80, 80]
```

2026-10-29 29 → 2026-12-01 80（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `6ce8d7a766c1` · [字段定义](../../DATASET.md)*
