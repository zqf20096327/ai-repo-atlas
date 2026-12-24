# Piyusinha/open-skydive-alternative

⭐ 20 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Piyusinha/open-skydive-alternative) · 个人维护

**macOS 边说边执行的语音电脑操作 agent，开源替代 Skydive**

Tandem 是一个 macOS 语音 computer-use agent：按下快捷键说话，它把当前窗口的可访问性树转成控件列表，连同语音一起发给用户选择的模型，并在语音未结束时即开始执行点击与输入。语音识别支持 Apple 本机识别（macOS 26+）或 Soniox。内置安全机制：发送/支付/删除前 10 秒倒计时，说话或移动鼠标即暂停，可随时接管。项目自述处于早期，尚无下载包，需从源码构建，仅在 Apple silicon 与 macOS 27 上实测过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音未说完即开始执行的分步执行机制
- 接入方式覆盖 ChatGPT 登录、Claude/OpenAI/OpenRouter API key、Claude Code 经 MCP 驱动及任意 OpenAI 兼容服务
- 高风险操作前 10 秒倒计时，语音或鼠标动作即暂停
- 通过 macOS accessibility 树读取屏幕控件，指针实时标注操作目标

## 适用场景

- 在 Mac 上用语音完成跨应用的窗口、文件与文档操作
- 发送邮件或删除文件前需要可见的倒计时确认
- 想自己选择接入模型并阅读源码的电脑操作 agent 用户

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Tandem is an open-source Skydive alternative for Mac: a voice computer-use agent that
> L6: acts while you are still speaking, with the AI you choose. Press a shortcut, say what you want, and
> L65: text, sends that with your words to the AI you chose, and runs each step the AI writes the moment it
> L112: |**Claude**|An Anthropic API key, kept in your Mac's keychain|What Tandem is built and measured with (Sonnet 5.5; 

## 星数曲线

```mermaid
xychart-beta
    title "Piyusinha/open-skydive-alternative 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 21
    line [3, 8, 18, 20, 20]
```

2026-12-18 3 → 2026-12-24 20（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7e2a3243b673` · [字段定义](../../DATASET.md)*
