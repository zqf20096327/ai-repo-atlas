# cedhuf/llooma

⭐ 10 · TypeScript · MIT · 推送 2026-10-27 · [GitHub](https://github.com/cedhuf/llooma) · [官网](https://llooma.eu) · 个人维护

**自托管 LLM 聊天应用：接入自选模型多端对话**

自托管的 LLM 聊天应用，Hollama 的 fork。用户自行接入 Ollama、OpenAI、Claude 或任意 OpenAI 兼容端点进行对话。功能包括多账户数据隔离、Persona（提示词/头像/知识绑定）、浏览器本地解析 PDF/表格/Word 文档、服务器端续跑生成、/compact 上下文压缩、MCP 工具接入、聊天机器人集成与全文检索。支持桌面与手机两套界面，可装为 PWA，界面有英语和法语。以 Docker 容器形式分发，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 接入 Ollama/OpenAI/Claude 及任意 OpenAI 兼容端点
- 浏览器本地解析 PDF/表格/Word 文档，不上传
- MCP 工具接入与 MCP Yard 聚合枢纽
- 服务器端续跑生成与 /compact 上下文压缩

## 适用场景

- 自托管一个私人或团队共用的 LLM 聊天界面
- 在手机上继续桌面端未完成的对话
- 通过 MCP 服务器给模型扩展工具能力

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: **A (less) minimal LLM chat app you host yourself.**
> L20: Bring your own models, from Ollama, OpenAI, Claude, Infomaniak or anything OpenAI-compatible, and
> L53: docker run --rm -d -p 4173:4173 --name llooma ghcr.io/cedhuf/llooma:latest

## 星数曲线

```mermaid
xychart-beta
    title "cedhuf/llooma 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `56ed39169450` · [字段定义](../../DATASET.md)*
