# AIScientists-Dev/academic-humanizer

⭐ 7,929 · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/AIScientists-Dev/academic-humanizer) · [官网](https://morphmind.ai) · 组织维护 · 中文 README

**去除学术论文/基金申请书 AI 痕迹的 Claude Code 技能**

以 SKILL.md 形式提供的学术文本编辑技能：面向用 AI 辅助写作的论文与基金申请书（NSF/NIH），按六层规则（AI 痕迹清单、学术惯例保留、声明与证据匹配、个人语气/目标会议校准、基金模式）执行审计与改写循环，改写时保留数字、引用与声明原样。作者声明其不生成结论、不编造数据、不为规避 AI 检测而设计，且使用仍需遵守投稿平台的披露政策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六层改写管线：AI 痕迹清单→学术惯例保留→声明↔证据匹配→语气/会议校准→基金模式
- 保留数字、引用与声明不变，仅调整措辞与语气
- 针对 NSF/NIH 申请书的独立模式，优先处理评审重点关注的前几页
- 纯 SKILL.md + 示例，可复用作 Codex/MorphMind 的技能或系统提示

## 适用场景

- 改写 AI 起草的论文段落，去除模板化措辞
- 打磨 NSF/NIH 申请书的 Specific Aims 等首部页面
- 参照作者已发表论文校准个人写作语气

## 场景标签

`AI 写作` `科研工具` · 领域:内容生成

## 证据(README 行号)

> L1: Academic Humanizer: personalized editing for AI-assisted academic drafts, keeping your voice and every claim, number
> L62: - **Sharpens clarity and voice:** trims generic AI phrasing ("paves the way", "extensive experiments", "to the best
> L73: git clone https://github.com/AIScientists-Dev/academic-humanizer ~/.claude/skills/academic-humanizer

## 星数曲线

```mermaid
xychart-beta
    title "AIScientists-Dev/academic-humanizer 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5646 --> 8136
    line [5853, 5991, 6229, 6345, 6489, 6596, 6697, 6812, 7000, 7096, 7142, 7186, 7234, 7291, 7411, 7465, 7502, 7525, 7572, 7628, 7653, 7720, 7758, 7783, 7820, 7877, 7929]
```

2026-11-24 5,853 → 2026-12-23 7,929（+2,076）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `6de3170e4938` · [字段定义](../../DATASET.md)*
