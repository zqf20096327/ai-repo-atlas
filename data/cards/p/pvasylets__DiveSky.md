# pvasylets/DiveSky

⭐ 5 · Swift · MIT · 推送 2026-12-16 · [GitHub](https://github.com/pvasylets/DiveSky) · 个人维护

**macOS 本地语音控制工具：用语音操作 Mac 应用**

面向 macOS 的语音控制应用：设备端语音识别、命令解析与派发在本地运行，通过 Accessibility 向目标应用发送按键与点击，支持本地 OCR 读取屏幕文本。直接命令无需语言模型或 API key；复杂请求可选用 Apple Intelligence、Ollama（本地视觉）或 OpenAI/Anthropic（远程）作为规划器。点击与输入类操作需逐次确认，计划最多 8 步。要求 Apple silicon、macOS 26+ 与 Xcode 26+，从源码构建运行，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 设备端语音识别与命令解析，直接命令无需 API key
- 可切换 Apple Intelligence / Ollama 本地视觉 / OpenAI、Anthropic 远程规划器
- 点击、插入等模型操作需逐次确认（Allow once），屏幕捕获仅保存在内存
- 命令序列最多 12 步，计划最多 8 个动作

## 适用场景

- 不用手操作 Mac 完成打开应用、滚动、点击等任务
- 口述并编辑社交平台帖子草稿后审阅插入
- 在安静环境下以语音驱动浏览器与日历操作

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L5: DiveSky — control your Mac by voice
> L37: on-device Speech Recognition. While a planner runs, **AI is thinking…** names
> L90: Direct commands work without an API key or a language model. The default planner is **Apple Intelligence**, when av

## 星数曲线

```mermaid
xychart-beta
    title "pvasylets/DiveSky 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-18 5 → 2026-12-24 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `45826acc0310` · [字段定义](../../DATASET.md)*
