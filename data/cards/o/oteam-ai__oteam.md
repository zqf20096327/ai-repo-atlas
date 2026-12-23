# oteam-ai/oteam

⭐ 32 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/oteam-ai/oteam) · [官网](oteam.ai) · 组织维护 · 中文 README

**团队自托管 AI 工作区：多用户共享 agent、技能与知识库**

自托管的团队 AI 工作区，通过 CLI 一键启动 Web 服务，让团队成员与多个 AI agent（pi、codex、opencode）协作。管理员统一配置 OpenAI 兼容模型渠道、API key 保留在服务端；技能与 MCP 服务器可发布给全队，成员按用户隔离会话与文件。按用户/模型记录 token 用量并支持月度配额。知识库上传文档后由 PageIndex 本地索引，回答附引用；agent 工具调用在 bubblewrap/Docker 沙箱中运行，并带权限上限与网络开关。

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

- 多用户多 agent：管理员集中配置模型渠道，成员互见 API key
- 内置技能市场（SkillHub.cn / skills.sh）与离线 MCP 市场，团队共享发布
- 知识库本地索引（PageIndex），回答附带针对当前问题的引用
- token 用量记录与月度配额，沙箱隔离执行工具调用

## 适用场景

- 团队自托管一套共享配置与知识库的 AI agent 工作区
- 管理员为成员统一发放模型渠道并设定用量配额
- 共享团队技能与 MCP 服务器，成员一键安装

## 场景标签

`聊天机器人` `RAG` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L7: oteam is a self-hosted AI workspace where your whole team works alongside AI agents (pi, codex, opencode) — shared c
> L58: - Admins configure OpenAI-compatible model providers once — API keys stay on the server, and members use the models

## 星数曲线

```mermaid
xychart-beta
    title "oteam-ai/oteam 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 28 --> 33
    line [29, 31, 32, 32]
```

2026-12-16 29 → 2026-12-23 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `576aaa2db42b` · [字段定义](../../DATASET.md)*
