# Piyusinha/open-skydive-alternative

⭐ 22 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Piyusinha/open-skydive-alternative) · 个人维护

**macOS 边说边做的语音 computer-use 代理，开源 Skydive 替代**

Tandem 是 macOS 上的语音 computer-use 代理：按快捷键说话，语音边识别边执行，在用户自己的应用中点击与输入。机制上把前台窗口解析为按钮/字段/文本列表，连同用户指令发给所选 AI，逐步执行返回的步骤；读屏依赖 accessibility 树与截图，流式视觉模型仍在开发中。通过 accessibility tree 读取应用界面。用户可自选 AI：ChatGPT 登录、Anthropic/Claude Code、OpenAI、OpenRouter 或任意 OpenAI 兼容服务器；语音识别可选 Apple 本机识别或 Soniox。安全机制包括高风险操作前 10 秒倒计时、语音/鼠标动作即暂停、随时接管。需 Apple silicon Mac，尚无下载包，需从源码构建。项目自称发布数日，仅一人一台 Mac 使用。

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

- 语音边说边执行：说话未结束即开始操作，菜单栏 overlay 显示识别与执行状态
- 自选 AI 后端：ChatGPT 登录、Claude API、Claude Code over MCP、OpenRouter、OpenAI 兼容服务器
- 安全设计：发送/支付/删除前 10 秒倒计时，语音或鼠标移动即暂停，Escape 双击终止
- 本机语音识别可选 Apple（macOS 26+）或 Soniox 流式转写

## 适用场景

- 用语音在 macOS 应用中完成打开、输入、文件整理等操作
- 无障碍场景下替代鼠标键盘操作 Mac
- 想自选模型并审阅代码的 Skydive 类语音代理用户

## 场景标签

`语音 Agent` `GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L9: Tandem is an open-source Skydive alternative for Mac: a voice computer-use agent that
> L68: **How it works.** Tandem turns the window in front into a short text list of its buttons, fields and
> L69: text, sends that with your words to the AI you chose, and runs each step the AI writes the moment it

## 星数曲线

```mermaid
xychart-beta
    title "Piyusinha/open-skydive-alternative 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 22
    line [3, 8, 18, 20, 21, 21]
```

2026-12-18 3 → 2027-01-02 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `b97a40e8d8d8` · [字段定义](../../DATASET.md)*
