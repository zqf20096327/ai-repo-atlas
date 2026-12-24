# elreco/opendive

⭐ 146 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/elreco/opendive) · [官网](https://elreco.github.io/opendive/) · 个人维护

**开源桌面 AI 代理：语音/文本控制 Win/Mac/Linux 应用**

面向 Windows、macOS 与 Linux 的免费开源桌面代理，可读取窗口、点击控件、切换应用并输入文字，跨已安装应用执行任务。内置本地命令无需调用模型即可执行；复杂任务通过 ChatGPT（Codex）、Gemini Live、OpenRouter 或本地 Ollama/Whisper 完成。提供 Dry run 预览、Background 后台窗口、Drive 前台控制、Guide 视觉辅助四种模式，每次桌面操作需用户审批，内置本地 MCP server 供编码代理接入。Windows 提供 Microsoft Store 与安装包，macOS/Linux 有安装包与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种工作模式：Dry run 预览、Background 单窗口、Drive 前台控制、Guide 视觉辅助
- 内置本地命令（如 open Firefox、scroll down）无需调用模型即可执行
- 本地 MCP server（stdio）可接入编码代理，屏幕图像与操作需单独审批
- 支持云端（ChatGPT/Gemini Live/OpenRouter）与本地（Ollama+Whisper）两种运行路径

## 适用场景

- 不动手操作键盘鼠标，用语音完成跨应用的桌面任务
- 让编码代理通过 MCP 操控桌面执行测试或操作流程
- 离线环境下用本地模型+Whisper 处理屏幕相关请求
- 对高风险桌面操作先预览再批准执行

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: # OpenDive · AI desktop control by voice or text
> L7: OpenDive is a free, open-source desktop agent for **Windows, macOS and Linux**. Ask it to work across the apps you a
> L39: The desktop companion has four modes. Choose **Dry run** to preview actions, **Background** to target one window, *

## 星数曲线

```mermaid
xychart-beta
    title "elreco/opendive 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 38 --> 155
    line [47, 68, 75, 92, 116, 130, 146]
```

2026-12-18 47 → 2026-12-24 146（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7808422a397b` · [字段定义](../../DATASET.md)*
