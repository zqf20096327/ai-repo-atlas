# MeganSuen/GovWriter

⭐ 11 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/MeganSuen/GovWriter) · 个人维护 · 中文 README

**面向体制内机构的公文写作智能体：证据核验、可续写、可审校**

基于 LangGraph 的写作 Agent，服务党政机关、事业单位与国企，按机构文体规则生成主持词、致辞、新闻稿等稿件。工作流分四个节点，具备证据清单留存、SQLite 事务性版本存储与可恢复执行；编辑可核查称谓礼仪、逐句追溯议程或材料依据、对比多版本并导出符合公文排版的 Word 文档。附带两个独立知识库（共 37 份材料）与角色登记表；幻灯片生成仍在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 45 条体制内写作规则约束措辞与礼仪核验
- durable graph checkpoint + SQLite 保留证据清单与不可变版本
- 逐句证据面板：将业务断言锚定到议程或原始文献
- 独立维护的两大知识库（23 份业务政策 + 14 份党建材料）

## 适用场景

- 为会议生成主持词、致辞与新闻稿并核对出席与称谓
- 对稿件中的政策表述追溯原始文件出处
- 多版本审校后导出符合公文格式的 A4 Word 文档

## 场景标签

`AI 写作` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L19: A LangGraph-powered writing agent for China's public-sector institutions — 体制内写作智能体.
> L174: - `app/` runs the Prepare, Select, Write, and Deliver nodes for ordinary news. A durable graph checkpoint and SQLi
> L76: The presentation brief uses the finalized speech as its source and specifies a template, a slide count, whether to 

## 星数曲线

```mermaid
xychart-beta
    title "MeganSuen/GovWriter 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2027-01-02"]
    y-axis "stars" 2 --> 12
    line [3, 4, 5, 8, 9, 10, 11, 11]
```

2026-12-18 3 → 2027-01-02 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `584bc8b72ef3` · [字段定义](../../DATASET.md)*
