# AIScientists-Dev/academic-humanizer

⭐ 8,020 · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/AIScientists-Dev/academic-humanizer) · [官网](https://morphmind.ai) · 个人维护 · 中文 README

**学术草稿去 AI 痕迹的编辑技能，服务论文与基金申请作者**

以 SKILL.md 形式提供的 Claude Code 技能，用于编辑 AI 辅助撰写的学术论文与基金申请书（NSF/NIH）：清除通用 AI 措辞（如 "In recent years..."、delve、rule-of-three），将动词强度与数据对齐，保留引用、数字与学术惯例；基金模式针对 NSF/NIH 首页优先结构。校准方式为对比作者已接收论文与获资助申请书。也可作为 Codex 与 MorphMind 的技能或系统提示运行。声明不生成发现、不改数据与引用，也不用于规避 AI 检测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六层处理流程：AI 痕迹目录→学术惯例保留→claim↔evidence 匹配→声音/期刊校准→基金模式
-  NSF/NIH 专用基金申请模式，优先处理评审重点首页
- 不更改数字、引用与参考文献
- git clone 后即可作为 Claude Code 技能，兼容 Codex/MorphMind

## 适用场景

- 修改 AI 辅助撰写的论文段落，去除通用措辞
- 准备 NSF/NIH 基金申请书的 Specific Aims 等页面
- 根据作者过往论文校准个人写作风格

## 场景标签

`AI 写作` `科研工具` · 领域:内容生成

## 证据(README 行号)

> L64: - **Sharpens clarity and voice:** trims generic AI phrasing ("paves the way", "extensive experiments", "to the best
> L75: git clone https://github.com/AIScientists-Dev/academic-humanizer ~/.claude/skills/academic-humanizer
> L78: It is a plain `SKILL.md` plus examples, so it also runs as a skill or system prompt for **Codex** and

## 星数曲线

```mermaid
xychart-beta
    title "AIScientists-Dev/academic-humanizer 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5793 --> 8172
    line [5991, 6229, 6345, 6489, 6596, 6697, 6812, 7000, 7096, 7142, 7186, 7234, 7291, 7411, 7465, 7502, 7525, 7572, 7628, 7653, 7720, 7758, 7783, 7820, 7877, 7929, 7974]
```

2026-11-25 5,991 → 2026-12-24 7,974（+1,983）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `61ac77f3a6b4` · [字段定义](../../DATASET.md)*
