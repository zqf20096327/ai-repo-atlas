# Yashwanth-pilli/ILLIP

⭐ 36 · Python · AGPL-3.0 · 推送 2026-11-11 · [GitHub](https://github.com/Yashwanth-pilli/ILLIP) · 个人维护

**本地优先的私有 AI 平台：聊天、27 个 agent、记忆与模型商店**

运行在用户自有硬件上的本地 AI 平台，聚合聊天、27 个角色化 agent、向量记忆与知识图谱、图像/视频生成、语音、浏览器自动化（Playwright）、插件市场与技能系统。通过硬件检测自动选择可运行的本地模型，默认 Ollama，另有 llamafile/AirLLM 本地后端及 OpenRouter/Groq 云端选项；DeepSeek 被策略性屏蔽。提供 zip 一键启动、PowerShell/Bash 安装脚本与 Agent SDK；AGPL-3.0 许可，闭源商用需另行联系作者获取商业授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27 个角色化 agent，任务路由与失败自动重试
- Qdrant 向量记忆 + Memory Ball 结构化记忆 + 自动知识图谱
- 本地模型自动检测硬件并推荐（GPU/RAM 检测）
- Telegram 手机端接入，语音本地转录

## 适用场景

- 在离线或隐私敏感环境下运行个人 AI 助手
- 用 27 个 agent 分工处理研究、写作、代码等任务
- 通过 Telegram 在手机上与家里电脑上的 AI 对话

## 场景标签

`AI 助手` `浏览器自动化` `视频生成` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L13: ILLIP AI is a portable, private, self-improving AI system that runs on your own hardware. It is not a chatbot. It i
> L66: ### Local Model Support

## 星数曲线

```mermaid
xychart-beta
    title "Yashwanth-pilli/ILLIP 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-12-02", "2026-12-08"]
    y-axis "stars" 30 --> 37
    line [31, 32, 33, 34, 35, 36, 36]
```

2026-11-08 31 → 2026-12-08 36（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `cf97cd97c36e` · [字段定义](../../DATASET.md)*
