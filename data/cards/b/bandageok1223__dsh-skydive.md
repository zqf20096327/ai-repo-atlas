# bandageok1223/dsh-skydive

⭐ 4 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/bandageok1223/dsh-skydive) · [官网](https://github.com/bandageok1223/dsh-skydive/releases/latest) · 个人维护 · 中文 README

**DeepSeek Harness 的桌面悬浮输入层插件，语音圈选驱动 Computer Use**

面向 DeepSeek Harness 桌面环境的插件：提供悬浮输入栏，支持文字输入、Windows 圈选屏幕截图附于指令、可选的连续本地语音（SenseVoice 识别 + Matcha/Vocos 合成）。任务运行在 DSH 的 Skydive 模式，通过官方 Computer Use 工具执行点击、输入、滚动等操作。窗口枚举、语音、OCR 在本机运行；文字、转写与截图发送给 DSH 配置的模型服务。支持 Windows x64 与 macOS，Linux 不在桌面支持范围，发布包经 GitHub Releases 下载并以 tgz 形式安装。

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

- 悬浮输入栏 + Windows Alt 圈选屏幕截图随指令发送
- 本地连续语音：SenseVoice 识别、Matcha + Vocos 播报，无唤醒词
- 任务经 DSH 官方 Computer Use 工具执行，非脚本模拟点击
- 可选本地 OCR 文字定位（rapidocr-onnxruntime，约 274 MB 依赖）

## 适用场景

- 用语音或圈选让模型代为完成桌面应用中的点击与输入操作
- 在不打断本地键鼠使用的情况下委托后台自动化任务
- 需要窗口枚举与 OCR 定位辅助的 GUI 自动化流程

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: 给 DeepSeek Harness 用的桌面悬浮输入层。可以直接打字，也可以圈选屏幕区域；指令交给 DSH 里的 Skydive 模式，由模型调用官方 Computer Use 完成点击、输入、滚动等操作。
> L17: - **连续语音（可选，默认关闭）**：在 **设置 → Skydive → 语音** 中开启后，可以持续聆听，不需要唤醒词；任务执行中补充的指令会排队，纠正性指令可以打断当前任务。识别使用本地 SenseVoice，播报使用本地
> L18: - **桌面操作**：任务运行在 DSH 的 **Skydive 模式**，使用 DSH 官方 Computer Use 工具，而不是直接调用系统脚本模拟点击。目标窗口会显示蓝色边框和虚拟指针；自己在别处使用键鼠时可以接管。

## 星数曲线

```mermaid
xychart-beta
    title "bandageok1223/dsh-skydive 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `37f30b017093` · [字段定义](../../DATASET.md)*
