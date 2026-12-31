# ooropuloo/AIPhoneCall

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/ooropuloo/AIPhoneCall) · 个人维护 · 中文 README

**给手机用户：让 AI 经蓝牙免持代打电话与代接来电**

把树莓派当作手机的蓝牙免持装置（HFP），通话音频经 WebSocket 即时接到用户自备的云端语音 AI，实现代拨电话、对话、整理结果与漏接代接；提供网页界面编辑号码表、知识库与通话记录，可通过 Muse 等 agent 以语音或指令完成设定。支持模拟通话与录音回放，通话记录含逐字稿与录音。ESP32 版尚在征求实作。知识库部分未做检索实现，仅将文字 FAQ 与号码表塞入提示词。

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

- 树莓派经蓝牙 HFP mSBC 接到 iPhone，音频转 WebSocket 即时语音 AI
- 代拨电话与漏接代接，支持按号码设定开场白，实测回应延迟约 0.65–0.97 秒
- 区网网页界面管理号码表、知识库、通话记录
- 提供 Claude Code skill 与 pbadmin.sh 让 agent 代为安装与改设定

## 适用场景

- 用语音让 AI 拨号询问营业时间并代为订位
- 漏接来电时让 AI 代接并留言问事由
- 为 LINE 等隐藏号码来电设置自动应答

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: 把一台小裝置當成手機的藍牙免持裝置（HFP），通話聲音即時接到雲端語音 AI，讓 AI：
> L46:   pi <-- "WebSocket 即時語音" --> ai["☁️ 雲端語音 AI"]
> L7: - **代打電話**：你說「幫我打給 XXX 問明天幾點開門」，AI 撥號、對話、掛斷，整理結果給你。

## 星数曲线

```mermaid
xychart-beta
    title "ooropuloo/AIPhoneCall 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 12
    line [5, 11]
```

2026-12-30 5 → 2026-12-31 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5eb0cc26cf5c` · [字段定义](../../DATASET.md)*
