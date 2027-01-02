# nyosegawa/muse-talk

⭐ 487 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/nyosegawa/muse-talk) · [官网](https://nyosegawa.com/en/posts/muse-talk/) · 个人维护

**让 Muse agent 搭建可与自创角色语音对话的空间模板**

一个 Muse 空间模板及配套 agent 技能说明：用户向 Muse 请求后，agent 读取 skills/muse-talk/SKILL.md，从一张底图生成十种表情头像并裁切，按角色性格逐句生成带情绪的回复，用 irodori-cpu（日语）或 koneko-cpu（其他语言）合成语音，浏览器内以 chibi-asr 或 Moonshine 做语音识别。限制：语音与 agent 同 VM 运行、VM 重启后停止；PC 端无麦克风，仅移动 App 可语音输入；语音模型许可禁止未经同意模仿他人声音。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从一张底图生成十种表情头像，逐句切换表情
- irodori-cpu/koneko-cpu 本地 TTS，日语语音延迟时以 chibi-tts 兜底
- 浏览器端语音识别（chibi-asr 或 Moonshine，首次下载 18–76 MB）
- 支持英语、日语、简体中文、韩语、西班牙语五种语言

## 适用场景

- 为自己的原创角色搭一个能说话、会变情的对话页面
- 用一张角色立绘与录音生成带语音的陪伴空间
- 让角色记住生日等个人信息并持续对话

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L13: muse-talk is a template for a Muse space, and the instructions Muse's agent follows to build it. You say something,
> L17: - **Muse itself writes the replies.** It gets the character's personality, way of talking and memories. Each senten
> L20: - **You can hear the character, and talk to them by voice.** The voice is made from your own recording or from a de

## 星数曲线

```mermaid
xychart-beta
    title "nyosegawa/muse-talk 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 168 --> 509
    line [196, 309, 362, 405, 433, 470, 474, 481, 481]
```

2026-12-24 196 → 2027-01-02 481（+285）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `09b9e84fd5b4` · [字段定义](../../DATASET.md)*
