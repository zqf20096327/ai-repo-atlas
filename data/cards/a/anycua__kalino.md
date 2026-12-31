# anycua/kalino

⭐ 339 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/anycua/kalino) · [官网](https://heykalino.com) · 组织维护 · 中文 README

**全双工语音桌面 Agent：说话即可点击、输入、打开应用**

Kalino 是面向 macOS/Windows/Linux 的开源语音计算机操作 Agent：语音在本地识别，模型按用户配置返回点击、输入等桌面操作，支持打断与中途改需求，发送/删除/支付前先询问。Rust 编译的单一程序，通过 uv 或安装脚本安装，语音模型约 1GB 首次下载。可用 ChatGPT 订阅、API key 或自建 OpenAI 兼容服务器（如 vLLM）作为模型后端；自建时截图与语音不上传云端。会话记录本地保存 14 天。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音始终在本机识别，自托管时数据不出本机
- 全双工：工作同时可监听并即时改需求或说 wait 停止
- 支持 ChatGPT 订阅登录、API key 或任意 OpenAI 兼容自建服务器
- SkyBench 榜单 macOS 与 Linux 开源 agent 均列第一（自述）

## 适用场景

- 用语音让电脑整理桌面文件、填表、发邮件
- 自托管模型实现数据不出本地的桌面自动化
- 中文语音指令操作电脑（--lang zh）

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L22: Kalino is the open-source Skydive: a voice agent for your computer. Say what you want, and it clicks, types and ope
> L36: Kalino runs on **Linux** (x86_64 and arm64, in an X11 session), on **macOS** 15+ with Apple silicon, and on **Windo
> L114: |`kalino --server http://127.0.0.1:8000/v1`|this time, your own model server, any OpenAI-compatible endpoint such 

## 星数曲线

```mermaid
xychart-beta
    title "anycua/kalino 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 35 --> 366
    line [62, 139, 174, 311, 339]
```

2026-12-26 62 → 2026-12-31 339（+277）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0a09d74f7a88` · [字段定义](../../DATASET.md)*
