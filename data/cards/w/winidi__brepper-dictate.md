# winidi/brepper-dictate

⭐ 62 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/winidi/brepper-dictate) · [官网](https://brepper.com) · 个人维护

**按键说话的离线语音输入工具，可转文字/邮件/翻译/问自己的 agent**

面向 Windows 与 Linux 的离线语音听写桌面应用：按住按键说话，在鼠标指针处的圆形菜单选择输出形态——原文输入、润色文本、英文翻译、完整邮件、短消息，或把问题连同选中的窗口内容发给自己的 AI agent。语音识别在本地 CPU 上由 NVIDIA Parakeet 模型完成，写作辅助默认用 llama.cpp 运行的小型本地模型，也可指向已有的 Ollama 或 LM Studio。Android 端可经 WireGuard 端到端加密把语音发到自己的 PC 识别。提供 exe/deb/AppImage 安装包与源码构建，AGPLv3 附附加条款。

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

- 本地 Parakeet 模型语音识别：德语及 25 种欧洲语言，无账户无遥测
- 圆形菜单选择输出：逐字/润色/翻译/邮件/短消息/自定 8 个切片
- 可接入 Hermes、Claude Code、Ollama、LM Studio 等 OpenAI 兼容 agent，附带窗口截图与划选文本
- Android 手机经配对二维码与 WireGuard 加密连接，通过 PC 完成识别

## 适用场景

- 在任意应用中按键口述并直接落成文字或邮件
- 离线环境下做德语等欧洲语言的本地语音输入
- 对着屏幕上的窗口用语音向自己的 agent 提问
- 用手机通过自己 PC 的模型做隐私听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: Offline voice dictation for Windows and Linux that types, writes emails, translates,
> L18: Brepper is an open-source alternative to cloud dictation apps like Wispr Flow. Your voice is turned into text **on 
> L78: - **Speech is recognized on your CPU.** German (parakeet-primeline) or 25 European languages (Parakeet TDT v3). Clo

## 星数曲线

```mermaid
xychart-beta
    title "winidi/brepper-dictate 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-24"]
    y-axis "stars" 51 --> 63
    line [52, 53, 54, 57, 60, 61, 60, 61, 62, 62]
```

2026-12-03 52 → 2026-12-24 62（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `94c5354352cd` · [字段定义](../../DATASET.md)*
