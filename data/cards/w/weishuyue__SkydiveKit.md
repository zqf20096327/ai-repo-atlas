# weishuyue/SkydiveKit

⭐ 119 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/weishuyue/SkydiveKit) · [官网](https://weishuyue.github.io/SkydiveKit/) · 个人维护 · 中文 README

**Mac 语音控制的桌面助手，接 DeepSeek 执行屏幕操作**

开源桌面助手：用户在 Apple silicon Mac 上用普通话语音下达指令，本地转录后连同屏幕截图发给 DeepSeek，由模型提出点击、滚动、键盘输入等操作，经用户确认策略后执行。支持跨窗口任务、目标追踪（如“合成 512 方块”直到达成）、任务中随时插话打断。通过截图近似实时画面，作者声明与实时视觉输入存在差距。以 DSH 插件形式分发，首次启动下载 Electron、Python 与本地语音组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地普通话语音识别（X-ASR 或 Whisper），语音指令控制 Mac
- 截图近似实时视频，检查后执行工具调用并跟进新截图
- 目标追踪器保留指令、核对进度，卡住时暂停任务
- 每次确认/无需确认两种授权模式，Esc 结束会话

## 适用场景

- 动口不动手地操作 Mac 应用与窗口
- 让助手持续执行多步任务直到达成目标
- 语音询问说话期间屏幕发生的变化

## 场景标签

`GUI 自动化` `语音识别` `多模态` · 领域:效率与自动化

## 证据(README 行号)

> L6: SkydiveKit is an open-source desktop assistant. OpenAI Skydive inspired its voice interaction and mid-task handoff. 
> L28: **SkydiveKit uses individual screenshots to approximate live video. There is still a substantial gap in visual cont

## 星数曲线

```mermaid
xychart-beta
    title "weishuyue/SkydiveKit 星数(近 16 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 128
    line [25, 43, 56, 64, 71, 79, 85, 89, 91, 93, 95, 97, 109, 115, 119, 119]
```

2026-12-17 25 → 2027-01-02 119（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `03bc673d31a5` · [字段定义](../../DATASET.md)*
