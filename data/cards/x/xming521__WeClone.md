# xming521/WeClone

⭐ 18,519 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/xming521/WeClone) · [官网](https://weclone.love) · 个人维护 · 中文 README

**用聊天记录构建个人 AI 分身的开源基础设施**

WeClone 提供构建 AI Twins 的开源基础设施，提供两条路径：WeClone Harness 通过 Codex plan 或 OpenAI 兼容 API 直接驱动分身，无需训练或 GPU；另一条对开源模型做 LoRA 微调（默认 Qwen2.5-7B-Instruct，约 16GB 显存）。核心机制包括从聊天记录提取交互式人生画像（每条事实可溯源、可编辑）、179 项语言风格特征分析、MCP 接口供 Claude Code 等助手读取画像，以及加密本地存储与逐条隐私分级。当前画像提取提示词为中文，英文聊天未经测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 1,14 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)
- 安装:pypi 包 `main` 月下载 1
- 平台:WINDOWS · 协议:—

## 能力要点

- WeClone Harness：API 驱动的分身，无需训练或 GPU，支持逐联系人关系与回复设置
- 从聊天记录生成分领域、逐条可溯源可编辑的人生画像
- 179 项语言风格特征，覆盖词汇、句法、语气、情感、修辞与节奏
- 默认加密本地存储，每条事实带隐私级别（public/normal/private/sensitive）

## 适用场景

- 用我的聊天记录微调一个说话像我自己的分身
- 让 Claude Code/Codex 等助手通过 MCP 读取我的人生画像
- 把分身部署到 Telegram、Discord、Slack、飞书等聊天平台
- 不训练不买 GPU，纯 API 跑一个有记忆的分身

## 场景标签

`微调` `聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L23: **WeClone provides open-source infrastructure for building AI twins.** Use your chat history to fine-tune a languag
> L33: - 🤖 **WeClone Harness**: an API-driven AI clone that needs no training or GPU. Using a Codex plan or any OpenAI-com
> L34: - 🎭 **Fine-tuned clone**: fine-tune an LLM on your chat history for AI that feels more human. Deploy it to Telegram

## 星数曲线

```mermaid
xychart-beta
    title "xming521/WeClone 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18446 --> 18524
    line [18455, 18454, 18452, 18453, 18458, 18470, 18474, 18475, 18478, 18479, 18485, 18482, 18488, 18487, 18488, 18492, 18496, 18494, 18495, 18500, 18501, 18507, 18514, 18515, 18518, 18518]
```

2026-12-04 18,455 → 2027-01-02 18,518（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4deb76ca87b3` · [字段定义](../../DATASET.md)*
