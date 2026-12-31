# winidi/brepper-dictate

⭐ 61 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/winidi/brepper-dictate) · [官网](https://brepper.com) · 个人维护 · 中文 README

**按住按键说话的离线语音输入工具，可选将话语转成打字/邮件/翻译或发给自有 AI agent**

面向 Windows 与 Linux 的离线语音听写工具：按住按键说话，在鼠标指针处的圆形菜单中选择话语的去向——原样输入、整理后的书面文本、英文翻译、完整邮件、短消息，或连同所指窗口内容一起发给自有 agent（Hermes、Claude Code、Ollama 等 OpenAI 兼容服务）。语音识别在本机 CPU 上由 NVIDIA Parakeet 模型完成，首次启动自动下载模型后无需联网。书写辅助通过本地 llama.cpp 跑 Gemma 4 或连接已装的 Ollama/LM Studio。可选 Recall（页面文字回忆）、Do it（语音操作电脑，beta）功能；Linux 圆形菜单需 X11 会话，Wayland 下部分功能受限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Parakeet 模型语音识别，CPU 即可，无账号无遥测
- 圆形菜单分流话语：输入/书面文本/翻译/邮件/发给自有 agent
- 可指向最多五个窗口，将标题、选中文本和截图随问题发给 agent
- Android 应用经 WireGuard 加密将语音发到自己的 PC 识别

## 适用场景

- 在任意应用中按住按键语音输入文字
- 对着网页用语音让 Claude Code 回答并继续在终端接续对话
- 语音生成完整邮件并直接插入 Gmail
- Android 手机通过自己的 PC 离线听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: Offline voice dictation for Windows and Linux that types, writes emails, translates,
> L18: Brepper is an open-source alternative to cloud dictation apps like Wispr Flow. Your voice is turned into text **on 
> L103: - **Speech is recognized on your CPU.** German (parakeet-primeline) or 25 European languages (Parakeet TDT v3). Cl

## 星数曲线

```mermaid
xychart-beta
    title "winidi/brepper-dictate 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-27", "2026-12-31"]
    y-axis "stars" 51 --> 63
    line [52, 53, 54, 57, 60, 61, 60, 61, 62, 61, 61]
```

2026-12-03 52 → 2026-12-31 61（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6c833c952d8a` · [字段定义](../../DATASET.md)*
