# Hye-steam/VantaCode

⭐ 21 · Kotlin · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Hye-steam/VantaCode) · [官网](https://hye-steam.github.io/VantaCode/) · 个人维护 · 中文 README

**在 Android 手机上运行的 AI 编程 Agent，内置 Linux 终端与编辑器**

运行于 Android 的通用 AI 编程 Agent，为 AiCode 的修改分支（GPL-3.0）。内置基于 Termux 与 PRoot 的 Alpine Linux 容器与多标签终端，AI 可读写文件、执行 shell 命令、运行构建工具；亦可将远程 SSH 服务器作为执行后端。不内置模型，通过 OpenAI / Anthropic / Gemini 协议接入自配供应商；相对原版新增插件商店、在线技能市场（SKILL.md）、多代理团队、定时任务、手机控制、Root 权限、语音输入与桌宠等扩展。Android 8.0+（arm64-v8a / x86_64），从 GitHub Releases 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Alpine Linux 容器与终端，也可用远程 SSH 作为执行后端
- 兼容 OpenAI / Anthropic / Gemini 协议，支持自定义供应商与多 Key 轮换
- 插件商店（60+ 插件）与在线技能市场，插件可注册供应商、工具与 MCP 服务器
- 多代理团队协作、定时任务、检查点回滚与 MCP 协议扩展

## 适用场景

- 在手机上不搭环境直接让 AI 写代码、调试、构建项目
- 把手机作为远程服务器的移动工作站操作 SSH 项目
- 用多个子代理组成团队并行调研与协作完成任务
- 给 agent 配置周期性提示词在后台自动执行任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L42: VantaCode 是运行在 Android 上的通用 AI 编程 Agent，把完整的 Linux 开发环境装进口袋：内置 Alpine Linux 容器与终端，AI 可以读写文件、执行 shell 命令、跑构建工具，写代码、调
> L66: - **AI Agent**：内置文件读写编辑、shell 执行、后台终端、代码与网页搜索、图片识别、待办清单等工具；流式输出、Markdown 实时渲染、上下文自动压缩
> L79: - **协议支持**：兼容 OpenAI / Anthropic / Gemini 协议，含 Responses，预置多家官方供应商并支持自定义；模型列表与价格可自定义

## 星数曲线

```mermaid
xychart-beta
    title "Hye-steam/VantaCode 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-17 20 → 2026-12-19 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `bbc106e5b6a8` · [字段定义](../../DATASET.md)*
