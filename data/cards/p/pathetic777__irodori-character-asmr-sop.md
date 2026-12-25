# pathetic777/irodori-character-asmr-sop

⭐ 24 · 推送 2026-12-23 · [GitHub](https://github.com/pathetic777/irodori-character-asmr-sop) · 个人维护 · 中文 README

**供 AI Agent 执行的 3D 双耳 ASMR 生产 SOP 技能包**

面向任意 AI 编程 Agent 的 SKILL.md 格式生产指南，规定使用 Irodori-TTS（v4-Large + Semantic-DACVAE-Japanese-32dim）合成 30–120 分钟以上长篇日语角色 3D 双耳 ASMR 与广播剧的 7 阶段流程：角色设定与共鸣画像、10 段无损素材筛选与两级锚点、语速预算与台本格式、敏感内容的多模型异步 Plan B 工作流、情绪连续性与 45 个官方 emoji 白名单 QA、程序化拟音与离散立体声母带处理，以及规避 29.2 秒推理截断等工程笔记。仓库本身不含模型或代码，仅提供技能文档与 README。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 阶段生产管线覆盖角色画像、素材筛选、台本 QA 到 3D 母带导出
- 以 SKILL.md 形式可直接投放给 Claude Code / Cursor / Codex / Antigravity 等编程 Agent
- 针对 ~29.2 秒推理截断与短句漂移给出分块策略（36–48 纯日文字符）
- 含敏感台本的解耦异步多模型 Plan B 工作流与 45 emoji 官方白名单 QA 门槛

## 适用场景

- 让 AI Agent 按工业流程合成指定角色的长篇日语 ASMR 音频
- 为多说话人广播剧项目复用成型的 TTS 生产检查清单
- 规避 Irodori-TTS 常见的截断、clamp 与语音漂移问题

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: > 一套可直接喂给任意 AI 编程 Agent（Claude Code / Cursor / Codex / Antigravity）的 **Irodori-TTS 长篇角色 3D 双耳 ASMR / 广播剧工业级生产全流程指南（S
> L5: An open-source **Agent Skill & 7-Stage Engineering SOP** for synthesizing long-form (30–120+ min), character-faithfu
> L24: Give your AI agent `SKILL.md` directly, or drop this folder into your agent's skills directory (for example `.agent

## 星数曲线

```mermaid
xychart-beta
    title "pathetic777/irodori-character-asmr-sop 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6 --> 25
    line [7, 12, 14, 16, 18, 20, 24]
```

2026-12-19 7 → 2026-12-25 24（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `34d99edf1547` · [字段定义](../../DATASET.md)*
