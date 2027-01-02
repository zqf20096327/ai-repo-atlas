# MiniMax-AI/cli

⭐ 2,292 · TypeScript · 推送 2026-12-04 · [GitHub](https://github.com/MiniMax-AI/cli) · [官网](https://platform.minimax.io/subscribe/token-plan) · 组织维护 · 中文 README

**MiniMax 官方 CLI：终端/Agent 生成文本、图像、视频、语音**

MiniMax 平台的官方命令行工具（npm 包 mmx-cli），支持文本对话（流式、JSON 输出）、文生图与图像编辑、异步视频生成、TTS 语音合成（30+ 音色）与语音转文字（多格式输出）、图像理解和网页搜索。支持 Global 与 CN 双区域端点，提供 OAuth（RFC 8628 设备授权）与 API key 两种认证方式，并可将 MiniMax 配置写入 Claude Code、Codex 等多种 coding agent。使用前需 Node.js 18+ 及 MiniMax Token Plan 订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本/图像/视频/语音/搜索五类生成命令，覆盖终端调用
- OAuth（设备授权+PKCE）与 API key 双认证，自动检测区域
- mmx agent setup 为 Claude Code、Codex 等 10 种 agent 写入配置
- 语音转文字支持 json/verbose_json/srt/vtt 输出与流式转录

## 适用场景

- 在终端或 CI 中调用 MiniMax 生成文本、图像和视频
- 用命令行批量做语音合成与会议录音转写
- 为本地 coding agent 配置 MiniMax 模型接入

## 场景标签

`图像生成` `视频生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L3:  The official CLI for the MiniMax AI Platform
> L4:  Built for AI agents. Generate text, images, video, and speech — from any agent or terminal.
> L31: npm install -g mmx-cli

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/cli 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2243 --> 2296
    line [2247, 2258, 2259, 2265, 2270, 2274, 2278, 2279, 2282, 2283, 2284, 2285, 2286, 2285, 2287, 2290, 2288, 2287, 2288, 2290, 2292, 2292]
```

2026-12-04 2,247 → 2027-01-02 2,292（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d0bfd9a945f1` · [字段定义](../../DATASET.md)*
