# elizabethfuentes12/demo-ai-video-editing-assistant

⭐ 15 · Python · MIT-0 · 推送 2026-12-15 · [GitHub](https://github.com/elizabethfuentes12/demo-ai-video-editing-assistant) · 个人维护

**用 Strands Agents 剪辑口播视频并提供现场语音演示助手的示例库**

面向录制口播视频的创作者/开发者的演示仓库：agent 接收含废镜头的原始素材并输出剪辑后的干净视频，提供 builder 与 toolbox 两种实现（builder 自行生成剪辑代码，toolbox 基于预写工具与 GoalLoop 校验、Mem0 记忆决策）。另含基于 BidiAgent 与 gpt-realtime-2.1 的语音 agent，用于现场运行演示步骤、回答观众问题与排练计时。运行需 OPENAI_API_KEY、ffmpeg、Python 3.12，builder 需 Node.js 22+，语音 agent 需 PortAudio 与麦克风；无需 AWS 账号。仓库给出两种方式的 token 成量对比与评测记录。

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

- 同一 Strands harness 的两种剪辑方式：builder 写代码与 toolbox 工具决策
- GoalLoop 校验失败时携带原因回送 agent 重试
- Mem0 记忆跨会话保留用户偏好
- BidiAgent 实时语音问答与演示步骤口令触发

## 适用场景

- 把含废镜头的口播素材自动剪成干净成片
- 现场演示时用语音 agent 代跑步骤并回答观众提问
- 对照 builder 与 toolbox 两种 agent 构建方式的成本与评测结果

## 场景标签

`语音 Agent` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L3: You record a talking-head video, you flub a line, you say "okay, from the top", and now you have 142 seconds of foot
> L27: The video demo is a request-and-answer agent: you give it a file and a request, and it returns a video. The stage d

## 星数曲线

```mermaid
xychart-beta
    title "elizabethfuentes12/demo-ai-video-editing-assistant 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 6 --> 16
    line [7, 13, 14, 15, 15]
```

2026-12-06 7 → 2026-12-17 15（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `51352e7c7eb9` · [字段定义](../../DATASET.md)*
