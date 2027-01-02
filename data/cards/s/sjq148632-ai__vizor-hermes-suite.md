# sjq148632-ai/vizor-hermes-suite

⭐ 53 · HTML · MIT · 推送 2026-12-12 · [GitHub](https://github.com/sjq148632-ai/vizor-hermes-suite) · 个人维护 · 中文 README

**Hermes Desktop 的高定主题、开机动画与全双工语音套件**

面向 Hermes Desktop 的主题与插件套件，包含四部分：vizor-neural WebGL2 3D 主主题（莫比乌斯玻璃核心、双侧边栏仪表台、工具调用语义感知、命令面板与快捷键）、vizor-boot-screen 开机简报动画、jingzhao-voice 后端语音插件（本地 SenseVoice int8 CPU 流式 STT 与 MiniMax 流式 TTS 全双工链路）、vizor-feed 全息视频叠层工具。提供 Windows/macOS/Linux 安装脚本，语音部分为可选项，需配置模型与 MiniMax API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebGL2 3D 莫比乌斯玻璃核心主题，三档光学色阶切换
- 本地 SenseVoice int8 CPU 流式 STT（~80ms 延迟，支持热更新纠错词表）
- MiniMax Speech 2.8 Turbo 流式 PCM TTS，实时切句
- 工具调用语义感知仪表台与任务灵动岛

## 适用场景

- 为 Hermes Desktop 换装科幻 HUD 风格主题与开机动画
- 在桌面端使用低延迟中文全双工语音对话
- 为实拍视频制作全息叠层后期素材

## 场景标签

`语音 Agent` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L14: > 一套面向 Hermes Desktop 的高定桌面主题、开机启动动画与低延迟中文全双工语音插件套件。
> L45: ### 3. `jingzhao-voice` · 全双工低延迟语音架构（后端插件）
> L46: - **本地 SenseVoice int8 常驻 CPU STT**（`~80ms` 延迟，独立隔离 Python venv，支持实时流式增量字幕 + 热更新中文/拼音纠错词表 `hotwords.json`）。

## 星数曲线

```mermaid
xychart-beta
    title "sjq148632-ai/vizor-hermes-suite 星数(近 16 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 56
    line [6, 10, 19, 23, 28, 30, 31, 34, 38, 41, 44, 47, 50, 51, 52, 52]
```

2026-12-16 6 → 2027-01-02 52（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2943dc8a02db` · [字段定义](../../DATASET.md)*
