# starixs/StarDive

⭐ 1,416 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/starixs/StarDive) · [官网](https://starixs.github.io/StarDive/) · 组织维护 · 中文 README

**给 macOS/Windows 用户的中中文语音桌面控制 Agent，可用自有密钥或本地模型**

面向 macOS 与 Windows 的原生中文语音桌面控制框架：按下快捷键后单句语音即执行，提供 Agent Island 随行小岛、后台（原生 AX/进程事件静默执行）与前台（真实键鼠投递）双模式，每次指令与批准步骤全量留痕，支持单应用共享边界、敏感字段加密与锁屏停麦等安全机制。模型接入方式：开源自编译版免登录、可用自有 API 密钥、自定义 Base URL 或本地模型（Ollama 等）；官方发行版需锐识账号、按积分计费。许可为 PolyForm 非商业许可，历史提交按 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台静默（原生 AX）与前台真实键鼠双模式，双击 Esc 随时接管
- 本地感知管线（macOS Swift Metal 帧差 + Windows 30fps 采样）与本地 ASR（Qwen3-ASR/SenseVoice/Whisper）
- 自有密钥、自定义 Base URL、Ollama/LM Studio/vLLM 本地模型与 MCP 接入
- MCP 服务暴露 11 个 freefall_* 工具，可连接其他 Coding Agent

## 适用场景

- 用中文语音指令让电脑代为操作指定应用（如填写、搜索、试玩网页游戏）
- 不希望键盘鼠标被接管时，用后台模式静默完成操作并全量留痕
- 已有 API Key 或本地模型（Ollama 等）的用户接入自有模型做桌面自动化
- 通过 MCP 把桌面操作能力挂到其他 Coding Agent 上

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5:  面向 macOS · Windows 的原生中文语音桌面控制框架 开源版免登录可用自有密钥与本地模型 · 版本对比 · 工作方式 · 下载指南 · 交流群
> L41: |**本地服务**|原生支持 **Ollama / LM Studio / llama-server / vLLM**、任意 OpenAI 兼容 `/v1` 接口（免 Key 可选）及 **ChatGPT 订阅（经 Codex C
> L51: |**后台**|「在搜索框输入苹果并搜索。」|客户端按控件能力通过原生 AX / 进程事件执行|**后台静默**|鼠标留给你；焦点不符、共享变更或效果不明时停止|

## 星数曲线

```mermaid
xychart-beta
    title "starixs/StarDive 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 1552
    line [49, 87, 283, 539, 708, 810, 922, 1031, 1416]
```

2026-12-21 49 → 2026-12-30 1,416（+1,367）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `86d27b8b8fb0` · [字段定义](../../DATASET.md)*
