# priyanshu-73/kairo

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/priyanshu-73/kairo) · [官网](https://kairo.grindos.in/) · 个人维护

**桌面 AI agent：看屏幕并代操作鼠标键盘，Linux+Windows**

开源桌面 computer-use agent：截取屏幕内容并读取辅助功能树，据此代用户移动鼠标、键入与点击，完成用户用语音或文字下达的任务。每次模型调用只发送屏幕变化部分并执行多步操作以降低延迟；鼠标被用户接管时立即停止，发送消息、删除文件等高风险动作需用户确认，屏幕图像与音频不落盘。模型自带 API key（存于系统 keyring），支持 OpenAI 兼容接口及本地模型。安装包覆盖 Windows 与部分 Linux 发行版，macOS 尚未提供；另有付费云版提供托管模型、同步与团队策略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 屏幕感知 + 辅助功能树读取，每次调用执行多个操作步骤
- 移动鼠标即时接管即停，高风险动作需确认
- BYOK：OpenAI/Anthropic/OpenAI 兼容接口及本地模型，key 存系统 keyring
- 支持 X11 与 Wayland（Wayland 部分功能受限）

## 适用场景

- 让 AI 代为执行桌面上的重复操作任务
- 用自然语言整理屏幕上正在编辑的内容
- 本地模型环境下保持数据不出本机地自动化电脑操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: An open-source AI that sees your screen and uses your mouse and keyboard for you, on **Linux** and **Windows**. Brin
> L16: Imagine a very fast helper sitting next to you. You say *"open my notes and turn the shopping list into a table"*. 
> L30: - **Bring your own key.** Use OpenAI, Anthropic or any OpenAI-compatible model, including local ones like Ollama or

## 星数曲线

```mermaid
xychart-beta
    title "priyanshu-73/kairo 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-21 5 → 2026-12-24 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1010297016dc` · [字段定义](../../DATASET.md)*
