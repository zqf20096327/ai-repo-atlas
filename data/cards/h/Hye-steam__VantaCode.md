# Hye-steam/VantaCode

⭐ 23 · Kotlin · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Hye-steam/VantaCode) · [官网](https://hye-steam.github.io/VantaCode/) · 个人维护 · 中文 README

**Android 上的 AI 编程 Agent，内置 Linux 终端与编辑器**

运行在 Android 上的通用 AI 编程 Agent，基于 AiCode 修改分支开发。内置基于 Termux 与 PRoot 的 Alpine Linux 容器，AI 可读写文件、执行 shell 命令、运行构建工具，也可将远程 SSH 服务器作为执行后端。支持插件系统与插件商店、SKILL.md 格式的在线技能市场、多代理团队协作、定时任务、MCP 协议扩展工具。内置 VantaCode 供应商提供免费模型，同时兼容 OpenAI/Anthropic/Gemini 协议与自定义供应商。要求 Android 8.0+，从 GitHub Releases 下载安装包使用。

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

- 内置 Alpine Linux 容器与终端，也支持远程 SSH 后端与 Shizuku 后端
- 插件商店（60+ 插件）与在线技能市场，装完 agent 按需加载
- 多代理团队群聊协作、并行子代理、定时后台任务
- 兼容 OpenAI / Anthropic / Gemini 协议，多 Key 轮换与供应商自定义

## 适用场景

- 在手机上不连电脑完成写代码、调试与构建
- 以 SSH 连接远程服务器，把手机当移动开发工作站
- 用多个子代理编成团队分工完成调研与审查任务
- 通过 MCP 与插件扩展 agent 的工具能力

## 场景标签

`编码 Agent` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L42: VantaCode 是运行在 Android 上的通用 AI 编程 Agent，把完整的 Linux 开发环境装进口袋：内置 Alpine Linux 容器与终端，AI 可以读写文件、执行 shell 命令、跑构建工具，写代码、调
> L44: 无需预先折腾环境：装好 App 就能开始写代码，不用电脑、不用自己搭环境。VantaCode 内置 VantaCode 供应商（vanta.loc.cc），开箱有免费模型可用；同时不绑定任何厂商，支持 OpenAI / Anthr
> L66: - **AI Agent**：内置文件读写编辑、shell 执行、后台终端、代码与网页搜索、图片识别、待办清单等工具；流式输出、Markdown 实时渲染、上下文自动压缩

## 星数曲线

```mermaid
xychart-beta
    title "Hye-steam/VantaCode 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-12-17 20 → 2026-12-25 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4595d2085165` · [字段定义](../../DATASET.md)*
