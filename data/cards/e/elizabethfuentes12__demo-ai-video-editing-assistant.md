# elizabethfuentes12/demo-ai-video-editing-assistant

⭐ 15 · Python · MIT-0 · 推送 2026-12-28 · [GitHub](https://github.com/elizabethfuentes12/demo-ai-video-editing-assistant) · 个人维护

**开发者演示项目：Agent 剪辑口播视频并提供语音演示助手**

基于 Strands Agents 构建的视频剪辑演示仓库：agent 将带废镜头的口播素材剪成成片，提供两种方式——builder 让 agent 自己编写剪辑代码（含字幕与标题），toolbox 使用预写工具与 GoalLoop 校验、Mem0 记忆做保留决策；另含基于 BidiAgent 的实时语音 agent，用于现场演示控制、观众问答与彩排计时。需要 OpenAI API key、ffmpeg，builder 另需 Node.js 22+，语音部分需 Python 3.12、PortAudio 与麦克风。README 说明成本对比（token 数与美元）与评测结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两种 agent 剪辑路径：builder 自写代码与 toolbox 决策+GoalLoop 校验
- BidiAgent 实时语音 agent（语音进出、演示中调用工具）
- 提供 token/成本对比与 Strands Evals 评分结果
- 无需 AWS 账号，两个演示均运行于 OpenAI

## 适用场景

- 把带废镜头的口播录制自动剪成干净成片
- 现场演示时用语音 agent 控制步骤并回答观众提问
- 彩排时让语音 agent 按流程计时指导

## 场景标签

`语音 Agent` `图像视频处理` · 领域:对话与助手

## 证据(README 行号)

> L3: You record a talking-head video, you flub a line, you say "okay, from the top", and now you have 142 seconds of foot
> L11: |`harness-two-ways/`|The same Strands harness edits a raw take two ways. The **builder** gets a shell and a skill a
> L12: |`stage-crew/`|Voice agents built with the Strands `BidiAgent` on OpenAI `gpt-realtime-2.1`. All of them answer out

## 星数曲线

```mermaid
xychart-beta
    title "elizabethfuentes12/demo-ai-video-editing-assistant 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2027-01-01"]
    y-axis "stars" 6 --> 16
    line [7, 13, 14, 15, 15]
```

2026-12-06 7 → 2027-01-01 15（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `738b5536d530` · [字段定义](../../DATASET.md)*
