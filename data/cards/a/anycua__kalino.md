# anycua/kalino

⭐ 391 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/anycua/kalino) · [官网](https://heykalino.com) · 组织维护 · 中文 README

**全双工语音桌面代理：说话即可点击、输入与打开应用**

开源的语音控制桌面代理，运行于 macOS、Windows 与 Linux。用户以语音或文字下达指令，程序在 GUI 中执行点击、输入与打开操作；支持中途修改请求即时重规划、说 wait 停止，发送/删除/付费前先询问。语音识别默认在本地进行，模型接入可选 ChatGPT 计划登录、API key 或自托管服务器（任意 OpenAI 兼容端点）。以 Rust 编译的单一程序分发，含桌面代理与语音识别组件；首次启动需下载约 1 GB 语音模型。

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

- 全双工语音：边执行边监听，中途可改请求或喊停
- 接入方式三种：ChatGPT 计划、API key、自托管 OpenAI 兼容服务器
- 语音识别默认本地执行，自托管模式下截图与控件信息不上云
- 会话记录本地保留 14 天，API key 存于本地文件

## 适用场景

- 用语音让电脑整理文件、填表、网购并确认后付款
- 边说话边改需求，让代理中途重排会议或改写邮件
- 自托管模型服务器上跑全离线的语音桌面操作

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L22: Kalino is the open-source Skydive: a voice agent for your computer. Say what you want, and it clicks, types and ope
> L37: Kalino runs on **Linux** (x86_64 and arm64, in an X11 session, or GNOME on Wayland as a preview), on **macOS** 15+ 
> L106: By default, speech is recognized on your computer, whichever model you use, so your voice never leaves it. If you 

## 星数曲线

```mermaid
xychart-beta
    title "anycua/kalino 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 31 --> 403
    line [62, 139, 174, 311, 339, 372, 372]
```

2026-12-26 62 → 2027-01-02 372（+310）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6a3dc10c5e73` · [字段定义](../../DATASET.md)*
