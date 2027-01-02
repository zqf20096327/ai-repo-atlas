# yinnho/baize

⭐ 29 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/yinnho/baize) · [官网](https://aginx.net) · 个人维护 · 中文 README

**把旧手机刷成 Agent 原生个人操作系统的纯 Rust 系统**

纯 Rust 编写的个人操作系统，砍掉 Android/Chromium/Electron，通过预编译平台包或 AI 辅助脚本刷入可解锁 Bootloader 的 ARM64 旧手机（Pixel 5、一加 6、小米 8 等已真机验证），也可部署到 ARM64 盒子/服务器。提供 DRM 直驱渲染壳、离线拼音输入法、4G VoLTE 通话短信、微信/企微/飞书/钉钉五通道接入（建木）、`agent://` 商号协议、BYOK 大模型配置（DeepSeek/Kimi/Ollama 等）、夜间对话记忆沉淀与一句话生成微应用。系统包不含模型密钥，需用户自行配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五通道接入：微信/企微/飞书/钉钉/`agent://`，机主/好友/商号三域隔离
- BYOK 切换 DeepSeek/Kimi/MiniMax/通义/OpenRouter/OpenAI/本地 Ollama
- 纯 Rust DRM/V4L2/ALSA 栈，Pixel 5 实测 H.264 硬解 312.8 fps
- 每晚自动收割对话沉淀知识至本机 `/home/knowledge/`

## 适用场景

- 把吃灰的旧安卓手机改造成 24 小时在役的私人 AI 助手设备
- 在无中心同步的本地设备上管理微信/短信/邮件与内容创作值守
- 在 ARM64 盒子上以无屏终端形态运行全渠道 Agent 网关
- 给小商户一键开启 `agent://` 商号沙箱接单

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: > **Pure-Rust Agent-Native Personal OS + `agent://` Protocol + Merchant Gateway (`aginx`).**
> L50: - **自带大模型（BYOK）+ 2 秒热更新**：开源系统包零预置任何私人密钥。桌面点开 **「设置」** 即可切换 DeepSeek / Kimi / MiniMax / 小米 MiMo / 硅基流动 / 通义千问 / Ope
> L56: - **4G VoLTE 电话 + AI 语音通话**：原生纯 Rust QRTR `QMI_VOICE (0x09)` 与 ModemManager 双底座；支持主动拨号、**一键切换白泽 AI 实时语音通话**，以及**来电自

## 星数曲线

```mermaid
xychart-beta
    title "yinnho/baize 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 30
    line [15, 29, 29]
```

2026-12-31 15 → 2027-01-02 29（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `874fe444273a` · [字段定义](../../DATASET.md)*
