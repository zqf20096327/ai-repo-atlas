# TomYang-TZ/Gstrl

⭐ 10 · Swift · MIT · 推送 2026-05-20 · [GitHub](https://github.com/TomYang-TZ/Gstrl) · [官网](https://tomyang-tz.github.io/Gstrl/) · 个人维护 · 中文 README

**macOS 手势+语音免手控工具：捏合移光标、握拳语音、双手问 Claude**

基于 Apple Vision 框架手部关键点检测与 SFSpeechRecognizer 的 macOS 控制工具：左手负责点击/输入动作，右手负责光标移动、滑动方向键与圈选截图，双手组合实现拖拽、滚动与 Tab 切换；握拳进入语音听写模式并可说 'press' 系列语音指令模拟按键。双手握拳可调用 Claude Code CLI 作为 AI agent，朗读回答并保留会话历史。所有手势与语音处理本地运行，需摄像头、macOS 14+ 与无障碍等系统权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手势映射点击、光标移动、圈选截图、拖拽与滚动
- 本地语音听写支持英文、中文、粤语、西班牙语
- 语音指令模拟按键组合（Cmd/Ctrl/Shift/Option）
- 双手握拳触发 Claude Code CLI 问答并朗读回复

## 适用场景

- 躺着或演示时不用鼠标键盘操作 Mac
- 演讲时用手势控制屏幕光标与翻页
- 圈选屏幕内容后直接向 Claude 提问

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Gstrl** adds gesture, voice, and AI agent control to macOS. **Pinch to move cursor. Swipe for arrows. Hold fists 
> L115: - Claude Code CLI — enables the AI agent feature (both-fists hold). Everything else works without it.
> L119: Gstrl uses Apple's Vision framework (`VNDetectHumanHandPoseRequest`) to detect hand landmarks from your webcam fee

## 星数曲线

```mermaid
xychart-beta
    title "TomYang-TZ/Gstrl 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `97becc6b32f4` · [字段定义](../../DATASET.md)*
