# bahdotsh/hopchat

⭐ 16 · Rust · MIT · 推送 2026-11-11 · [GitHub](https://github.com/bahdotsh/hopchat) · 个人维护

**局域网端到端加密终端聊天，附本地模型问答与智能家居控制**

基于 Offline Protocol SDK 与 ratatui 构建的终端聊天应用：同一网络内的节点通过 UDP 多播与 DNS-SD 自动发现，消息经 MLS（RFC 9420）端到端加密，历史以 XChaCha20-Poly1305 落盘，无服务器、无账号。功能含大厅、私聊、MLS 群组、加密文件传输（≤100MB）、待办与提醒、离线消息补投递。接入 Ollama 本地模型后可用 `@ai` 提问、`@home` 以自然语言控制 Wiz/Tuya 灯具、LG/Android TV 与打印机，并支持群内共享或聚合多机算力运行模型。仅支持 macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UDP 多播 + DNS-SD 自动发现节点，MLS (RFC 9420) 端到端加密
- `@ai` 在任意会话中调用本地 Ollama 模型，支持共享与多机池化模型（/pool）
- `@home` 自然语言控制 Wiz/Tuya 灯具、LG webOS 与 Android/Google TV
- 加密文件传输、待办提醒、离线补投递，无服务器架构

## 适用场景

- 在无互联网的局域网内进行加密群聊与传文件
- 与室友共用一个人的本地模型进行群内 AI 问答
- 用自然语言控制客厅的灯、电视和打印机
- 给自己记待办和定时提醒，数据不出本机

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: hopchat is a terminal chat app built on the Offline Protocol SDK and ratatui. Peers on the same network find each o
> L16: It's also a remote control for the room you're in. Mention `@home` to dim the lights or put something on the TV, an
> L36: - **`@home`.** Plain English becomes actions on Wiz and Tuya lights, LG webOS TVs and Android or Google TVs, and an

## 星数曲线

```mermaid
xychart-beta
    title "bahdotsh/hopchat 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-07", "2026-12-12", "2026-12-17", "2026-12-31"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-12-01 13 → 2026-12-31 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `01e4dd4b537d` · [字段定义](../../DATASET.md)*
