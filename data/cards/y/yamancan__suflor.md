# yamancan/suflor

⭐ 5 · Swift · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/yamancan/suflor) · 个人维护

**Mac 通话提词器：听到问题即时显示你的准备答案**

面向需要与 AI agent 协同准备通话的 Mac 用户（客户、面试、路演）。Suflör 监听通话，将问题转写并以用户语言显示，再从简报文件夹中匹配准备好的答案，逐行跟随语音滚动展示；未准备的问题由 agent 基于用户笔记生成建议并标注 AI。工作流依赖 Claude、Codex 或 Gemini 等 agent 事先撰写简报。需 Apple silicon Mac、macOS 26、Xcode 构建源码，密钥来自 ElevenLabs 或 OpenRouter。许可为 MIT 加 Commons Clause，商用需作者许可。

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

- 监听通话并实时转写问题，按准备好的答案逐行提词
- AI 从用户自己的笔记为未准备的问题生成建议并标注
- 语音转写与回答生成支持 ElevenLabs / OpenRouter，并有回退顺序
- 简报为 ~/Suflor/briefs 下的独立 Markdown 文件夹，密码等字段自动脱敏

## 适用场景

- 与客户或投资人通话时即时调出准备好的回答
- 外语通话中看到母语问题与准备好的答案
- 面试或项目 kickoff 前，让 agent 预演对方可能问的问题

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: **Works directly with your agent.** Claude, Codex or Gemini knows you and prepares the meeting.
> L35: There is no form to fill in. The agent you already use does the work, and Suflör gives it the instruction and check
> L56: You need a Mac with Apple silicon, macOS 26, Xcode and a key from ElevenLabs or OpenRouter.

## 星数曲线

```mermaid
xychart-beta
    title "yamancan/suflor 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-27 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c02d9cb5029c` · [字段定义](../../DATASET.md)*
