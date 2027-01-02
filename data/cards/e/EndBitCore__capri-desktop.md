# EndBitCore/capri-desktop

⭐ 3 · JavaScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/EndBitCore/capri-desktop) · 个人维护

**Windows 桌面 AI 伴侣：本地/云模型驱动的动画角色与 PC 工具**

基于 Electron 的 Windows 桌面伴侣应用，动画角色可在桌面移动并停靠窗口，围绕角色集成流式聊天、文件与程序操作、笔记/任务/计时器组件、内嵌浏览器、迷你播放器、屏幕截图分析与文本翻译修正，以及由触发器和动作组成的命令/场景编辑器。模型接入支持四种方式：内置 llama.cpp 运行 GGUF 本地模型、连接现有本地服务器（Ollama/LM Studio 等）、云 API 及自定义 OpenAI 兼容端点；语音识别本地使用 GigaAM v3 与 sherpa-onnx，仅支持俄语并需单独下载模型。需 Windows 10/11 x64，源码运行需 Node.js 22.5+，代码采用 PolyForm Noncommercial 1.0.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 llama.cpp 运行 GGUF 模型，或连接 Ollama/LM Studio/云 API/OpenAI 兼容端点
- 桌面动画角色：跨显示器移动、停靠窗口、情绪面板与可编辑性格/记忆
- Agent 执行 PC 操作：文件、程序、窗口、文本输入与 Windows 工具，带确认模式
- 触发器+动作的命令/场景编辑器与技能/插件扩展机制

## 适用场景

- 在 Windows 桌面通过聊天让 AI 代理执行文件和程序操作
- 用本地模型在离线环境运行桌面 AI 伴侣
- 为重复任务配置触发器和自动化场景
- 截图选区后进行图像分析和文本翻译修正

## 场景标签

`AI 助手` `语音识别` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **ИИ-компаньон на рабочем столе Windows**
> L19: Для общения можно выбрать встроенную локальную модель, собственный сервер или облачный сервис. Выполнение действий 
> L63: |Встроенный локальный|Capri запускает llama.cpp и выбранную GGUF-модель|

## 星数曲线

```mermaid
xychart-beta
    title "EndBitCore/capri-desktop 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `29ffd994ba91` · [字段定义](../../DATASET.md)*
