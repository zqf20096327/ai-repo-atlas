# hyorman/copilot-proxy

⭐ 10 · TypeScript · MIT · 推送 2026-09-14 · [GitHub](https://github.com/hyorman/copilot-proxy) · 个人维护

**通过 OpenAI 兼容 API 使用 GitHub Copilot 模型的代理服务器**

提供 CLI 与 VS Code 扩展两种形态的代理服务器，把 GitHub Copilot 模型暴露为标准 OpenAI API 端点（/v1/chat/completions、/v1/responses、/v1/embeddings、/v1/assistants、/v1/skills），供任意 HTTP 客户端调用。CLI 基于 @github/copilot-sdk，经 GITHUB_TOKEN 或设备码流程认证，面向无头/服务器/CI 场景；VS Code 扩展走 Language Model API，支持 embeddings。另提供 Skills API 以 SKILL.md 清单管理版本化技能包并注入系统提示词。README 声明面向研究、实验与本地原型，非生产用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点：chat completions、responses、embeddings、assistants
- CLI（npx 安装，copilot-sdk 后端）与 VS Code 扩展（Language Model API 后端）双形态
- Skills API：版本化技能包上传、引用或 base64 内联注入提示词
- 认证支持 GITHUB_TOKEN 环境变量或设备码流程

## 适用场景

- 在任意 OpenAI 兼容客户端中调用 GitHub Copilot 模型
- 在 CI/服务器等无头环境中以 API 形式使用 Copilot
- 为 agent 应用托管并注入版本化技能包

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: OpenAI-compatible proxy server for GitHub Copilot. Use Copilot models through standard OpenAI API endpoints from any
> L8: |**Backend**|`@github/copilot-sdk`|VS Code Language Model API|
> L14: > This project is not affiliated with GitHub, Microsoft, or OpenAI. It is intended for research, experimentation, a

## 星数曲线

```mermaid
xychart-beta
    title "hyorman/copilot-proxy 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `e8c57ab65fee` · [字段定义](../../DATASET.md)*
