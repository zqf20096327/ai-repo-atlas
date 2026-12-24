# native-bond-lab/Jev-Interaction

⭐ 262 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/native-bond-lab/Jev-Interaction) · [官网](https://pupunpu-jev-interaction.hf.space/) · 组织维护 · 中文 README

**给编码 agent 加全双工语音：语音对话 Claude Code 与 DeepSeek Harness**

语音交互引擎，以插件形式接入 Claude Code 与 DeepSeek Harness：用户口头下达任务，agent 后台执行、按需语音汇报进度、可随时插话，并支持声纹识别只响应主人声音。核心机制是级联管线（语音识别→Jev 决策→语言模型→语音合成），轮次控制由 Jev 以毫秒级回答自然语言选择题并经策略转换为动作，全部决策可读、可改、可在录音上重放。通过 pip/Docker 安装，支持网页界面或纯插件两种形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 轮次决策为自然语言选择题+概率+策略文本，可读可改可重放
- 语音识别/合成/语言模型各节点均可自选，含本地无 key 模式与 OpenAI 兼容端点
- 声纹识别仅响应主人声音，旁人说话不唤醒
- 四种通话时刻各有独立动作集，决策日志附概率与理由

## 适用场景

- 写代码时口头向 Claude Code 下达任务并听进度播报
- 长任务运行中随时插话打断或追问
- 按人设（陪伴/客服/导师/面试官）配置不同通话风格
- 在自有代码中嵌入全双工语音通话能力

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **Talk to your coding agent. It listens while it works.** Full-duplex voice for Claude Code and DeepSeek Harness, on
> L45: **Full duplex from a cascade.** Speech recognition → Jev's decisions → any language model → any speech synthesis. T
> L113: In Claude Code or DeepSeek Harness, one command brings up a voice companion for the session you are in: you talk t

## 星数曲线

```mermaid
xychart-beta
    title "native-bond-lab/Jev-Interaction 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 114 --> 275
    line [127, 147, 171, 184, 195, 196, 205, 213, 216, 221, 222, 223, 228, 233, 234, 235, 236, 238, 239, 242, 250, 256, 261, 262, 262]
```

2026-11-25 127 → 2026-12-24 262（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dca96e14e6f7` · [字段定义](../../DATASET.md)*
