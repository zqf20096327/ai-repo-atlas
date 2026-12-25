# DejavuMoe/tgseek

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/DejavuMoe/tgseek) · 组织维护 · 中文 README

**自托管多平台 AI 社群助手与机器人，注重安全边界**

以 TypeScript/Bun 运行的自托管个人助手与社群机器人，通过 Cordis v4 通道插件接入 Telegram、Discord、飞书/Lark、Slack、QQ（OneBot v11）、企业微信与个人微信。核心不含平台代码，插件运行时从市场安装。AI 部分包括模型网关（OpenAI/Anthropic/Gemini 协议、多模态、TTS/STT）、分层记忆与自学习、引用来源的知识库、MCP 与沙箱执行、SKILL.md 技能、Zero-Trust 三层鉴权、RBAC 六能力分域授权。提供 ghcr 容器镜像与非 root 只读文件系统运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型网关：OpenAI/Anthropic/Gemini 协议，free fallback 链与多模态槽位
- 运行时插件商店：SHA-256 校验、热升级、权限审批
- Zero-Trust Prompting：入站/工具裁剪/执行器三层代码级鉴权
- 分层记忆与学习：事实抽取、lessons、技能草稿生成与撤销

## 适用场景

- 为 QQ/Telegram/Discord 等多平台社群部署一个 AI 问答与运维机器人
- 知识库问答群：strict 模式只依据上传文档回答并引用来源
- 通过自然语言指令执行群管理（禁言、删消息等）
- 在沙箱中运行 shell 任务与文件处理并回传图表/报告

## 场景标签

`聊天机器人` `AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: A self-hosted personal assistant that learns and evolves with use; conversations and memory are isolated per person 
> L10: - **Model gateway**: OpenAI Chat Completions and Responses, Anthropic and Gemini protocols, ten provider presets (f
> L24: |**Plugins that do real work**|A plugin can add tools and slash commands, react to messages, joins and reactions, p

## 星数曲线

```mermaid
xychart-beta
    title "DejavuMoe/tgseek 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `33758c6c3bbe` · [字段定义](../../DATASET.md)*
