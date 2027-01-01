# ReallyFloppyPenguin/UltraDive

⭐ 12 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ReallyFloppyPenguin/UltraDive) · [官网](https://reallyfloppypenguin.github.io/UltraDive/) · 个人维护

**开源桌面 computer-use AI agent：语音或文字指挥它替你点击输入**

跨 Windows/macOS/Linux 的桌面自动化 agent：用户以打字或语音下达请求，程序持续抓取屏幕帧并驱动真实鼠标键盘执行点击与输入；提供悬浮 pill 状态栏、连续帧流式执行动作、语音经本地 Whisper 或音频模型直接输入、会话 Markdown 转写等机制。通过 OpenRouter 免费额度、Claude Code CLI 或本地模型（Ollama/LM Studio）运行，要求模型支持图像输入。含 Esc Esc 中断、敏感操作倒计时确认与安全复核模型。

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

- 实时视频流式架构：持续抓取变化帧并在动作执行期间模型仍可见屏幕
- 语音输入支持本地 faster-whisper 转写或音频直入 Omni 类模型
- 支持 Claude Code CLI、OpenRouter 免费模型、Ollama/LM Studio 本地及任意 OpenAI 兼容服务器
- 安全机制：Esc Esc 中止、敏感操作可取消倒计时、二阶段安全复核模型

## 适用场景

- 用语音或一句话让 agent 代为操作桌面应用完成任务
- 在沙箱显示中自动化测试页面交互流程
- 在本地开源模型上研究 computer-use agent 架构

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: **UltraDive is a free, open-source computer-use AI agent: you tell it what to do, by typing or speaking, and it
> L21: press Esc Esc and it stops. It runs on open-weight models through
> L149: |Ollama (local)|`ollama:qwen2.5vl:7b`|none|

## 星数曲线

```mermaid
xychart-beta
    title "ReallyFloppyPenguin/UltraDive 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 13
    line [6, 7, 8, 9, 11, 12, 12]
```

2026-12-21 6 → 2027-01-01 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `196730f5cdad` · [字段定义](../../DATASET.md)*
