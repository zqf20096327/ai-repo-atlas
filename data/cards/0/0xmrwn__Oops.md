# 0xmrwn/Oops

⭐ 3 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/0xmrwn/Oops) · [官网](https://0xmrwn.github.io/Oops/) · 个人维护

**macOS 菜单栏应用：在任意 App 内用 LLM 修正、听写、改写文本**

面向 macOS 用户的文本修正与听写工具：通过 Accessibility API 读取焦点编辑器中的选中文本或草稿，按 ⌃⌘W 将其连同指令发给用户所选的模型，校验返回的逐项编辑后就地应用，且绝不发送消息；可保护代码、URL、路径等片段，敏感字段与终端类应用被排除。听写功能按住快捷键录音，默认经 transcribe.cpp 在本机转写，也可用 OpenAI API key 走云端转写。要求 Apple silicon 与 macOS 26+，从官网下载或源码构建，不接受外部 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Accessibility API 就地读取并改写任意 Mac 应用中的文本
- 编辑校验机制：保护代码/URL/路径，拒绝改写或回复式输出
- 听写默认本地转写（transcribe.cpp），可选 OpenAI 云端转写
- 支持 ChatGPT 登录、Claude Code CLI、OpenAI API 及 OpenAI 兼容本地服务器

## 适用场景

- 在邮件或文档编辑器里一键修正英文草稿
- 按住快捷键在任意输入框口述文字
- 接入本地推理服务器在离线环境下使用

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: A macOS menu-bar app that corrects text in the focused editor. Select a passage,
> L12: It also takes dictation: hold the Dictate shortcut, talk, and Oops writes what
> L48: Speech is turned into text on the Mac by

## 星数曲线

```mermaid
xychart-beta
    title "0xmrwn/Oops 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `128722abd5aa` · [字段定义](../../DATASET.md)*
