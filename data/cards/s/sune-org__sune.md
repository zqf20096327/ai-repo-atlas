# sune-org/sune

⭐ 50 · JavaScript · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/sune-org/sune) · [官网](https://sune.planetrenox.com) · 组织维护

**自带 API key 的多模型聊天前端，浏览器与 Android 可用**

Sune 是一个面向终端用户的聊天应用：通过 OpenRouter、OpenAI、Google、Anthropic 的 API key 接入各家模型，按模型名前缀选择 provider。每个 "sune" 模块封装模型、采样设置、系统提示及可选 HTML/脚本，可切换与分享，并有内置商店。会话与配置存于浏览器本地，回复经小型开源代理转发以在锁屏时保持流式输出，支持 GitHub 同步备份。以静态站点（Vite）提供网页版，另有 Android APK 封装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenRouter/OpenAI/Google/Anthropic key，前缀选择 provider
- sune 模块：模型+设置+系统提示+自定义 HTML/脚本，可分享与商店安装
- 聊天内渲染 LaTeX、图表、分子结构与乐谱
- GitHub 同步线程与 sune 配置

## 适用场景

- 在浏览器或手机上用自备 key 与各家模型对话
- 创建不同模型与 persona 的聊天模块并在设备间同步
- 为某个用途定制带独立界面和脚本的聊天模块

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  A chat app for every AI model, in your browser or on your phone.
> L17: - **Any model, your key.** OpenRouter, OpenAI, Google and Anthropic keys all work. A prefix on the model name picks
> L71: Sune runs in your browser. Threads, sunes, settings and keys are stored there, not on Sune's servers. Replies are r

## 星数曲线

```mermaid
xychart-beta
    title "sune-org/sune 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-19", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 47 --> 52
    line [48, 49, 50, 51, 50, 50]
```

2026-11-08 48 → 2026-12-08 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a28095fb22e0` · [字段定义](../../DATASET.md)*
