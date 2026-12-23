# maketheproduct/flowstay

⭐ 22 · Swift · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/maketheproduct/flowstay) · [官网](https://flowstay.app) · 个人维护

**macOS 菜单栏语音转录应用，全应用内即时听写并自动粘贴**

运行于 FluidAudio 的 macOS 菜单栏应用，提供系统级快捷键触发的语音转录，转录结果可自动粘贴到任意应用；支持 Toggle/按住说话等热键模式并通过 UserDefaults 持久化。Personas 功能可调用 Apple Intelligence（本地）、OpenRouter（云端 OAuth）或本地 Claude Code CLI 对转录文本做改写或直接回答。需 macOS 26+ 与麦克风、辅助功能权限；从源码用 Swift 构建或从官网下载 release，代码以 Apache-2.0 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 FluidAudio 的系统级语音转录与自动粘贴
- 可配置 Toggle/按住说话（Fn 或自定义快捷键）热键模式
- Personas 支持 Apple Intelligence 本地模型、OpenRouter 与 Claude Code CLI
- Strict rewrite 模式强制结构化改写输出

## 适用场景

- 在任意 macOS 应用中用语音代替打字输入文本
- 通过快捷键随时开始/停止听写，保持工作流不中断
- 对转录文本用 AI persona 做改写或追问

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Flowstay is a macOS menu bar app for fast transcription with smart workflows, running on FluidAudio.
> L60: - Toggle transcription shortcut defaults to `Option+Space`, and you can customize it in Settings.
> L74: - Apple Intelligence (on-device, macOS 26+)

## 星数曲线

```mermaid
xychart-beta
    title "maketheproduct/flowstay 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-23"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-24 21 → 2026-12-23 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2150b14be383` · [字段定义](../../DATASET.md)*
