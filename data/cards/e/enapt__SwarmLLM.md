# enapt/SwarmLLM

⭐ 94 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**本地与跨设备协作运行开源聊天模型的桌面应用**

用 Rust 编写的免费应用，在本机运行开源模型（Meta、Google、Alibaba、Mistral 等发布）提供网页聊天界面；模型过大时通过 libp2p 与其他互联网上的计算机分层接力运行。提供 OpenAI 与 Anthropic 兼容 API，可接入 Claude Code、Continue、Home Assistant 等工具。提供 Windows/macOS/Linux 安装包、.deb/.rpm 与 Docker 镜像，支持 21 种语言，自动更新。公共群集参与时对话部分可见，README 明确提示勿传敏感内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型按层切分由多台计算机接力运行，每台只保存一部分
- 提供 OpenAI/Anthropic 兼容 API，第三方工具可直接接入
- 模型分块校验，损坏副本被替换
- 完全本地运行时对话不离开本机，提供 Private Mode

## 适用场景

- 在本机运行开源模型作为私人助手
- 给 Claude Code/Continue 等编码工具接本地开源模型
- 运行单机放不下的 27B-70B 模型
- 家庭/办公室/学校内网多台设备组队共享算力

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: SwarmLLM is a free app that gives you a ChatGPT-style assistant running on
> L100: - **A free coding assistant.** Point Claude Code, Continue, Cline or another
> L114:  or Anthropic's API — chat apps, agent frameworks, Home Assistant, OpenClaw —

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 16 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-29", "2026-11-30"]
    y-axis "stars" 59 --> 97
    line [66, 67, 68, 70, 62, 82, 84, 85, 86, 87, 88, 90, 91, 93, 94, 94]
```

2026-10-28 66 → 2026-11-30 94（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `fb0272badd9b` · [字段定义](../../DATASET.md)*
