# anycua/kalino

⭐ 311 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/anycua/kalino) · [官网](https://heykalino.com) · 组织维护 · 中文 README

**面向桌面用户的全双工语音 agent：说话即操作电脑**

macOS/Linux/Windows 上的开源语音 agent，用户以语音下达指令，程序通过点击、键入、打开应用等 GUI 操作执行任务；全双工设计使其边听边做，可中途改需求、说 wait 即停，发送/删除/支付前先询问。语音识别在本地完成，模型可选 ChatGPT 订阅、API key 或自托管 Qwen4（自托管时截图与语音不出本机）。Rust 编译的单一程序，安装包约 1 GB 语音模型，macOS 需授予屏幕录制/辅助功能/输入监控/麦克风四项权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全双工语音交互：边听边执行，可中途重规划
- 本地语音识别，语音数据不离开本机；自托管模型时截图也留在本地
- GUI 操作方式执行：点击/键入/打开应用，涉及发送、删除、支付前先询问
- 支持多种接入：ChatGPT 订阅登录、API key、任意 OpenAI 兼容自托管服务

## 适用场景

- 对着电脑说一句话，让 agent 帮我整理桌面文件、填表格
- 语音下单购物，让它付钱前先问我
- 在内网用自托管模型跑语音 agent，数据不出本地

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: Kalino is the open-source Skydive: a voice agent for your computer. Say what you want, and it clicks, types and ope
> L88: Kalino works in your apps as you would, by clicking and typing. Change the request halfway and it re-plans at once.

## 星数曲线

```mermaid
xychart-beta
    title "anycua/kalino 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 38 --> 335
    line [62, 139, 174, 311]
```

2026-12-26 62 → 2026-12-30 311（+249）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d3fde006bcfe` · [字段定义](../../DATASET.md)*
