# kevinchennewbee/PenglaiAgent

⭐ 14 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kevinchennewbee/PenglaiAgent) · [官网](https://penglai.pages.dev) · 个人维护 · 中文 README

**让不懂终端的用户在本地安装并用微信/飞书调用的 AI Agent 桌面发行版（已停维护）**

DeepSeek Harness（DSH）的本地优先桌面发行版：DSH 负责 Agent 本体，蓬莱提供安装包、首次引导、更新、按 Workspace 隔离的记忆、消息通道接入与本地语音。自 0.5.0 起从自托管个人助手转型为 DSH 发行版。2026 年 9 月 DeepSeek 发布官方桌面版后，项目于 2026 年 12 月 23 日停止维护，0.6.6 为最终版本，README 提供迁移与卸载指引，代码按 MIT 许可保留供 fork。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微信、飞书、钉钉等聊天平台的消息通道接入
- 按 Workspace 隔离的记忆包与本地语音识别/合成（ASR、MOSS-TTS）
- 提供 macOS/Windows/UOS LoongArch 安装包及 SHA-256 校验
- MIT 许可保留源码，含决策记录 docs/decisions.md 供参考

## 适用场景

- 不想用终端的用户在本地装一个 AI Agent
- 通过微信或飞书远程调用家里的个人助手
- 参考聊天平台接入、本地语音、安装包构建的实现

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: 蓬莱想让不懂终端的人，也能在自己的电脑上装好一个 AI Agent，并用微信、飞书叫得动它。
> L19: DeepSeek Harness（DSH）的桌面发行版：
> L20: DSH 负责 Agent 本身，蓬莱负责安装包、首次引导、更新、记忆、消息通道和本地语音。

## 星数曲线

```mermaid
xychart-beta
    title "kevinchennewbee/PenglaiAgent 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `00afe94664c8` · [字段定义](../../DATASET.md)*
