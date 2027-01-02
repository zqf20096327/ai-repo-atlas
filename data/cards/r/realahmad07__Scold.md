# realahmad07/Scold

⭐ 42 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/realahmad07/Scold) · [官网](https://realahmad07.github.io/Scold/) · 个人维护

**Windows 桌面 AI 代理：用语音/文字代你操作应用、浏览器和文件**

面向 Windows 终端用户的开源桌面代理：用户以语音或文字下达指令，代理在本地应用、浏览器和文件中执行整理桌面、填写文档、操作设置、网页检索等任务；执行中可跟随屏幕状态校验每一步，并接受中途纠正与暂停。模型侧自带 key 接入（Gemini/Groq/OpenAI/Anthropic/OpenRouter），也可自动发现本机 Ollama 与 LM Studio。数据与密钥仅存本机，无自建服务器。提供 Windows 安装包，源码需 Node.js 22+；Mac/Linux 仅为无桌面控制的预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音边说边执行，可随时中断与纠正，重启后恢复进度
- 自带密钥接入多家模型，并自动发现本地 Ollama/LM Studio
- Scold Guard 在无 AI 情况下检测钓鱼页面、远程控制等风险
- 敏感操作先询问，Esc 双击全局停止，绝不输入密码/卡号

## 适用场景

- 一句话整理凌乱的桌面文件
- 开会时让代理进会议记录要点并传达决策
- 用免费额度组合的轻量/重量模型跑日常自动化任务
- 让代理在 Ubuntu 虚拟机里完成课程实验

## 场景标签

`GUI 自动化` `AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: A free, open-source AI agent that works in your apps, browser and files while you watch.
> L36: - **Uses your apps.** Works in Windows apps, your browser, and Word, Excel and PowerPoint.
> L59: - **Works with your key.** Gemini, Groq, OpenAI, Anthropic, OpenRouter, or a model on your own PC: Scold finds Olla

## 星数曲线

```mermaid
xychart-beta
    title "realahmad07/Scold 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 34 --> 43
    line [35, 41, 42, 42]
```

2026-12-30 35 → 2027-01-02 42（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `89b0a4d4160c` · [字段定义](../../DATASET.md)*
