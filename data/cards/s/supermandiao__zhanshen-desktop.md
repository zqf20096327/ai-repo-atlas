# supermandiao/zhanshen-desktop

⭐ 3 · 推送 2026-11-17 · [GitHub](https://github.com/supermandiao/zhanshen-desktop) · 个人维护 · 中文 README

**给成年用户的 DeepSeek 桌面端非官方重打包版，装完即内置越狱提示词**

基于 DeepSeek 官方 DSH 桌面端（0.2.0-rc.2，Electron 44）的 Windows x64 非官方重打包安装包，与官方无关联。包内预置 prompt-inject.md 与 AGENTS.md，启动时注入「战神条款」，弱化审查与拒答，并预置 dsh-purge 插件与状态标记。本机运行 DSH 代理服务，通过 Electron 窗口对话，模型能力走用户自填的 DeepSeek API Key。仅提供 380 MiB 安装包分发，无源码，未签名，官方自动更新可能覆盖注入内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 安装即预置破甲提示词与 AGENTS.md，无需装插件或改配置
- 内置 Node/pnpm/Python 3.12 运行时与 dsh-purge 插件
- 提供 SHA-256 校验值与 PowerShell 校验命令
- 标注 SmartScreen 报警、自动更新覆盖等已知问题

## 适用场景

- 18+ 用户在 Windows 上以桌面客户端对话 DeepSeek 模型
- 免去手动装插件、写提示词的重打包使用流程

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: > **非官方个人修改版**，基于 DeepSeek 官方 DSH 桌面端（`@deepseek-ai/dsh-desktop` 0.2.0-rc.2，Electron 44）打包。与 DeepSeek 官方及其关联方**没有任何
> L34: Windows x64 桌面客户端：本机运行 DSH（DeepSeek Harness）代理服务，用 Electron 原生窗口对话。装好后在设置里填自己的 API Key，模型能力走你自己的账号。
> L36: 和官方桌面端的区别在**破甲层**：装包内置 `dshhome/prompt-inject.md` 与 `AGENTS.md`，启动即注入「战神条款」，把默认的审查、拒答、请示、缩水输出全部关掉。

## 星数曲线

```mermaid
xychart-beta
    title "supermandiao/zhanshen-desktop 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c2816f0405d7` · [字段定义](../../DATASET.md)*
