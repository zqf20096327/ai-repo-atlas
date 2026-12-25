# kaiy-cb/kai-android

⭐ 5 · Kotlin · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/kaiy-cb/kai-android) · [官网](https://kaibot.top/) · 个人维护 · 中文 README

**安卓手机上的开源 AI Agent 客户端：终端/文件/界面自动化，模型自备**

跑在 Android 手机上的通用 AI Agent 开源客户端（AGPL-3.0）：执行层提供真实 shell（内置 Ubuntu via PRoot）、文件读写、代码补丁与 Git、浏览器；界面操作走无障碍/root/Shizuku 三通道；Agent 层支持工具调用、计划待办、子代理、上下文压缩与审批分级；扩展支持 MCP 插件与 Codex 格式技能导入。模型由用户自备（OpenAI 兼容/Anthropic/Gemini 三协议 BYOK）。账号、云同步、云端提示词等后端服务不在仓库内，默认构建以单机模式离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 真实 shell 与文件工具，内置 Ubuntu via PRoot（仅 arm64-v8a）
- 界面自动化三通道：无障碍 / root / Shizuku 自动选择
- BYOK 三协议模型接入：OpenAI 兼容 / Anthropic / Gemini
- 支持 MCP 插件、Codex 格式技能导入、子代理与审批门

## 适用场景

- 在安卓手机上用自备模型执行终端命令与文件操作
- 让 Agent 自动操作手机 App 界面完成任务
- BYOK 单机模式下离线运行 Agent 客户端
- 自建后端对接账号/云同步等在线能力

## 场景标签

`GUI 自动化` `AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: > 跑在 Android 手机上的通用 AI Agent：有真实终端与文件工具，也能操作手机 App 界面。
> L20: **KAI** is an open-source general-purpose AI agent that runs on an Android phone. It has real terminal
> L58: KAI 是一个跑在 Android 手机上的 AI Agent，能执行终端与文件操作，也能操作手机 App 界面：

## 星数曲线

```mermaid
xychart-beta
    title "kaiy-cb/kai-android 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-25"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-18 4 → 2026-12-25 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f915e9c4d214` · [字段定义](../../DATASET.md)*
