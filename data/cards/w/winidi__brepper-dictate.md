# winidi/brepper-dictate

⭐ 61 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/winidi/brepper-dictate) · [官网](https://brepper.com) · 个人维护

**Windows/Linux 离线语音输入工具：按键说话并选择文字去向**

按住热键说话、松开后在指针处的圆环菜单中选择输出形式：原样输入、润色文本、英文翻译、成套邮件、短消息，或将问题连同所选窗口内容交给自己的 AI agent。语音识别在本地 CPU 上由 NVIDIA Parakeet 模型完成（德语或 25 种欧洲语言），写作辅助由本地 llama.cpp/Gemma 4 或已有 Ollama/LM Studio 承担。Windows 提供 exe 安装包，Debian 系提供 deb，其他 Linux 提供 AppImage；Android 端可经 WireGuard 端到端加密把语音转发到自己的 PC 识别。首次启动下载约 650 MB 语音模型，此后离线运行。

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

- 本地 CPU 语音识别（Parakeet，无需联网、无账号）
- 指针圆环菜单选择输出：原文/润色/翻译/邮件/短消息
- 窗口内容附带提问，可接入 Claude Code、Ollama 等 OpenAI 兼容 agent
- Android 端经 WireGuard 直连 PC 远程听写

## 适用场景

- 在任意应用中按键说话代替打字
- 口述生成完整邮件或翻译文本
- 对着屏幕上的窗口向自己的 agent 提问
- 手机通过 PC 实现隐私优先的远程听写

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Offline voice dictation for Windows and Linux that types, writes emails, translates,
> L18: Brepper is an open-source alternative to cloud dictation apps like Wispr Flow. Your voice is turned into text **on 
> L77: - **Speech is recognized on your CPU.** German (parakeet-primeline) or 25 European languages (Parakeet TDT v3). Clo

## 星数曲线

```mermaid
xychart-beta
    title "winidi/brepper-dictate 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 51 --> 62
    line [52, 53, 54, 57, 60, 61, 60, 61, 61]
```

2026-12-03 52 → 2026-12-17 61（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `e514ee119b96` · [字段定义](../../DATASET.md)*
