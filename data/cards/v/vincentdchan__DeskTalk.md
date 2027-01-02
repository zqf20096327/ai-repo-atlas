# vincentdchan/DeskTalk

⭐ 10 · TypeScript · MIT · 推送 2026-05-12 · [GitHub](https://github.com/vincentdchan/DeskTalk) · [官网](https://www.desktalk.ai/) · 个人维护

**AI 原生桌面环境：对话操控窗口并按需生成应用**

在浏览器中运行的 AI 原生桌面环境（自称从零为 AI 设计的操作系统实验）：每个应用向 AI 暴露可调用动作，用户通过自然语言或语音让 AI 操作窗口、调用动作、编辑内容；核心概念 LiveApp 为 AI 按对话生成的自包含 HTML 应用，可跨会话持久化、就地编辑，支持执行 shell 命令、内置 KV 与集合存储、使用自带 Web 组件库。通过 npm 全局安装后以 desktalk start 启动，或使用 Docker 镜像运行并挂载持久卷。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个应用向 AI 暴露动作，系统可通过对话编程操控
- AI 按对话生成 LiveApp（自包含 HTML 应用），可持久化与跨会话重启动
- LiveApp 经 DeskTalk bridge 执行 shell 命令并读取系统状态
- 提供 npm 全局安装与 GHCR Docker 镜像（含数据/配置持久卷）

## 适用场景

- 在浏览器中用自然语言让 AI 桌面代为操作窗口与内容
- 对话式生成仪表盘、追踪器、可视化等小型工具并长期保存
- 用 Docker 自托管一个 AI 桌面环境

## 场景标签

`AI 助手` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: An AI-native desktop environment that runs in your browser.
> L19: DeskTalk is AI-native. Apps are designed for AI first. You describe what you want in natural language or voice, and
> L23: You don't install most of your software in DeskTalk — you generate it. Tell the AI what you need and it creates a *

## 星数曲线

```mermaid
xychart-beta
    title "vincentdchan/DeskTalk 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7c6d6d09e1a8` · [字段定义](../../DATASET.md)*
