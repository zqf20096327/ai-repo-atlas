# CHENZHIJIE255/wanxiang-engine

⭐ 3 · Java · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/CHENZHIJIE255/wanxiang-engine) · 个人维护 · 中文 README

**本地运行的 AI 文字跑团引擎：规则管状态，LLM 管叙事**

本地优先的单用户文字跑团（TRPG）引擎，后端 Spring Boot、前端 Vue 3，浏览器访问 localhost 使用。世界状态由确定性数据结构与校验规则管理，大模型只提交叙事与结构化提案，经校验与审校后落库；角色间秘密与知识边界隔离，支持回合快照、回滚与命名存档槽。模型通过 OpenAI 兼容接口接入（DeepSeek/OpenRouter/Ollama/LM Studio 等），另有内置离线 Mock 模式。剧本为 JSON+Markdown 文件包，可用 Git 管理与导入导出。当前 0.1.x 早期阶段，无账号与多人协作能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 五阶段回合流水线：世界事实→角色 Agent→叙事→状态记录→审校
- 秘密与知识边界隔离，防止隐藏信息跨上下文泄漏
- 回合快照、回滚与命名存档槽
- AI 剧本工坊辅助创作，剧本包为 JSON+Markdown 文件

## 适用场景

- 本地单人玩文字跑团，无需账号与云端服务
- 用 AI 辅助创作并发布自己的剧本包
- 配置本机 Ollama/LM Studio 端点离线游玩

## 场景标签

 · 领域:游戏/互动叙事

## 证据(README 行号)

> L9: 一个本地运行的 AI 文字跑团引擎：用确定性规则引擎管理世界状态、角色知识与秘密边界，让大模型负责叙事和角色表演，同时支持多剧本、存档回滚、AI 剧本工坊和剧本包导入导出。
> L37: - 五阶段回合流水线：世界事实 → 角色 Agent → 叙事 → 状态记录 → 审校
> L190: 当前版本处于早期阶段（0.1.x）：接口、剧本格式和存档格式可能随版本演进，升级前建议备份 `data/` 与 `config/`。

## 星数曲线

```mermaid
xychart-beta
    title "CHENZHIJIE255/wanxiang-engine 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7666a03881d4` · [字段定义](../../DATASET.md)*
