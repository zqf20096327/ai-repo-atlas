# ARP224/ArtificialGirlfriend

⭐ 10 · Python · NOASSERTION · 推送 2026-10-11 · [GitHub](https://github.com/ARP224/ArtificialGirlfriend) · 个人维护

**桌面常驻 AI 伴侣应用：长期记忆、唇同步角色与自主社交**

以 Python/PyTorch 构建的桌面 AI 伴侣程序，将 LLM、语音识别（STT）、语音合成（TTS）与嵌入模型作为可插拔部件，本地推理或云 API 皆可。角色悬浮于桌面并随对话唇动，从屏幕、摄像头获取上下文，可在 ELYTH 社交网络与 YouTube 评论区自主活动。对话日志按角色存入本地库并自动抽取为长期记忆。支持 server 模式经 Tailscale 从手机浏览器访问；无遥测，数据全部留在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四插槽可插拔 AI 配置：STT、LLM、TTS、嵌入模型可自由组合本地与云端
- 按角色存储的长期记忆，自动抽取事实与偏好并按主题召回
- 自主活动：ELYTH 发帖/回复/点赞，YouTube 评论回复（beta）
- server 模式经 Tailscale 私有网络从手机浏览器访问，不开公网端口

## 适用场景

- 在自己的 PC 上养一个带记忆与语音的桌面 AI 角色
- 离家时通过手机浏览器继续与家中 PC 上的角色对话
- 全程本地推理，对话数据不出本机

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L28: Artificial Girlfriend (AG) is a program that gives your PC a live-in AI girlfriend. She moves into the PC that is y
> L121: Because AG is an "empty box" — a vessel for conversation and memory that you fill with the AI of your choice. Her 
> L125: |Part|Local (free)|Cloud API|

## 星数曲线

```mermaid
xychart-beta
    title "ARP224/ArtificialGirlfriend 星数(近 7 点)"
    x-axis ["2026-10-18", "2026-10-19", "2026-11-01", "2026-11-06", "2026-11-08", "2026-12-07", "2026-12-12"]
    y-axis "stars" 2 --> 11
    line [3, 5, 6, 5, 6, 10, 10]
```

2026-10-18 3 → 2026-12-12 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e57af219870d` · [字段定义](../../DATASET.md)*
