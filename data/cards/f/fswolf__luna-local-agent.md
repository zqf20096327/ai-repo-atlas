# fswolf/luna-local-agent

⭐ 39 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/fswolf/luna-local-agent) · [官网](https://github.com/fswolf/luna-local-agent/wiki) · 个人维护

**全本地多模型 AI agent：语音、视觉、记忆与工具执行**

在本地运行多个小模型协作的常驻 agent：主聊天模型生成回复并选工具，旁路模型处理语音转文字、文字转语音、图像、语义搜索与相关性排序；harness 在会话间维护事实、笔记、教训、情绪值与家庭成员身份。工具覆盖文件、命令、邮件、网络研究、Home Assistant 与 MCP 服务器，每步需用户批准。逐 token 概率与推理记录可实时查看。默认角色为带 Live2D/VRM 立绘的猫娘，预设可切换为助手/伴侣/主播。通过 LM Studio 或 llama.cpp 调模型，桌面应用或源码安装，Linux 优先。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多本地模型协作：Whisper 语音识别、Kokoro TTS、视觉与语义搜索各由独立模型承担
- SQLite 长期记忆库带浏览器编辑器，按说话人区分记忆
- 逐 token 概率、推理暂存与实时监控的可解释性视图
- 工具执行需审批，含 MCP 生态接入与 Home Assistant 家居控制

## 适用场景

- 在家中部署本地语音助手，控制灯光、插座和恒温器
- 研究 agent 的推理过程与 token 级置信度
- 搭建带情绪状态与长期记忆的桌面 AI 伴侣
- 通过手机或平板在房间间走动对话

## 场景标签

`语音 Agent` `AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: Luna isn't one model. A chat model generates the replies and picks the
> L54: - LM Studio or llama.cpp: the local model. Any model with tool calling should work; the installer picks one for you
> L91: Everything runs locally. No cloud APIs required.

## 星数曲线

```mermaid
xychart-beta
    title "fswolf/luna-local-agent 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-01", "2027-01-02"]
    y-axis "stars" 29 --> 40
    line [30, 31, 39, 39]
```

2026-12-03 30 → 2027-01-02 39（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `60a5b94f8bab` · [字段定义](../../DATASET.md)*
