# dotoridot/korean-humanizer

⭐ 21 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/dotoridot/korean-humanizer) · [官网](https://github.com/dotoridot/korean-humanizer/wiki) · 个人维护

**AI 生成韩文自然化编辑技能，供 Claude Code/Codex 使用**

以 Agent Skill 形式提供的韩文编辑目录：按语境给出改写候选，删除 AI 生成文本中的生硬表达，同时保留事实、语气、不确定性与条件；已自然的文本保持不变。通过 Skills CLI 安装到 Codex 或 Claude Code，以 /korean-humanizer 或 $korean-humanizer 调用，也支持把 PROMPT.md 作为其他 LLM 的系统提示词独立使用。README 附两种 CLI 在 LinkedIn/邮件/营销文案上的对比输出，并提供禁用词、偏好替换与品牌语音的自定义方式。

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

- 保留意义与语气的韩文表达编辑目录，含语境化改写候选
- 可作为 Claude Code/Codex 技能安装，也可作独立提示词用于其他 LLM
- 支持禁用词、偏好替换与持久品牌语音配置
- README 附 Claude Code 与 Codex CLI 的原始输出对比记录

## 适用场景

- 润色 AI 生成的韩文邮件、LinkedIn 帖子或营销文案
- 为团队定义并复用统一的韩文品牌语气
- 在其他 LLM 中粘贴提示词实现同样的韩文自然化编辑

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Edit awkward phrasing in AI-generated Korean text while keeping the original meaning and tone. Use Korean Humanize
> L14: Use `korean-humanizer` for expression editing that preserves meaning and tone. Use the independent korean-humanizer

## 星数曲线

```mermaid
xychart-beta
    title "dotoridot/korean-humanizer 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-10", "2026-12-21"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-22 19 → 2026-12-21 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `02c1576e6b66` · [字段定义](../../DATASET.md)*
