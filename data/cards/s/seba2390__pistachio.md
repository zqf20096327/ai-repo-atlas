# seba2390/pistachio

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/seba2390/pistachio) · [官网](https://seba2390.github.io/pistachio/) · 个人维护

**pi 编码代理的原生桌面客户端：一键部署本地模型与语音/图像/文档功能**

用 Rust 与 GPUI 编写的桌面应用，作为 pi coding agent 的图形界面运行（以 `pi --mode rpc` 启动并渲染其事件流）。提供聊天与代码两种会话、项目组织、SSH 远程运行、沙箱与权限门控、后台会话与分支。本地能力包括扫描硬件推荐本地模型并一键下载运行、本地语音转写、PDF/Office/EPUB 文档解析、本地图像生成。macOS/Linux 提供 Homebrew、deb/rpm/压缩包安装，Windows 为实验性支持；应用可自动安装 pi 及其 Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描本机或 SSH 远端硬件，推荐并一键运行合适的本地模型
- 本地语音转写与本地图像生成，数据不出本机
- 沙箱限制 agent 命令可见范围，推送与签名需经确认门控
- 同一会话可在桌面应用与 pi 终端之间无缝切换

## 适用场景

- 为 pi 编码代理配置图形化界面并管理多个会话
- 在本地硬件上以一键方式运行 LLM/图像生成/语音转写
- 通过 SSH 在自己的服务器上运行 agent 而密钥留在本地

## 场景标签

`编码 Agent` `图像生成` `文档解析` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L15: **Pistachio is an open-source, native desktop app for the pi coding agent.**
> L20: Pistachio runs pi itself (`pi --mode rpc`) and draws pi's own event stream, so a session behaves
> L32: - **Local models in one click.** Pistachio scans your computer's hardware, or another device's

## 星数曲线

```mermaid
xychart-beta
    title "seba2390/pistachio 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `d92403f51f0a` · [字段定义](../../DATASET.md)*
