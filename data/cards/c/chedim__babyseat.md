# chedim/babyseat

⭐ 22 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/chedim/babyseat) · 个人维护

**图结构记忆驱动的本地 AI 聊天座席，可接入 Home Assistant**

babyseat 是一个以图数据库为记忆层的本地聊天程序：对话知识以实体形式存于一个图字段中，模型通过 entity_query/read/write/create/update/delete 与 run_cliff 四类工具读写该字段，并用自维护的 banner 在轮次间延续上下文而无需重放历史。核心为 Rust 编写的 cliffvm 程序加单个 SQLite 文件，默认后端是本地 Ollama，也支持任意 OpenAI 兼容端点与 claude CLI 开发者模式；提供 HACS 集成使其成为 Home Assistant 的 Assist 对话代理。当前无 Windows 构建，0.7 Python 版已退役。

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

- 记忆以实体图组织，模型用四类字段工具读写并可加载/替换自身 pack
- 默认本地 Ollama 后端，亦支持 OpenAI 兼容端点与 claude CLI 开发者模式
- HACS 集成使其成为 Home Assistant Assist 对话代理
- 本地严格鉴权：仅监听 127.0.0.1，每条路由需签名 token

## 适用场景

- 在浏览器里与一个长期记住我的文件与工作上下文的聊天助手对话
- 让 Home Assistant 的语音助手由这个座席来回答
- 将本地模型接入聊天并让模型自主管理记忆结构

## 场景标签

`Agent 记忆` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L6: babyseat is an AI seat whose memory is a graph the model itself programs. You talk to one chat; the model answers th
> L26: - **The model works on the field, not on a prompt.** Field tools only: `entity_query`, `entity_read`, `entity_write
> L29: - **Home Assistant.** A HACS integration runs the seat inside Home Assistant (or connects to one you run), makes it

## 星数曲线

```mermaid
xychart-beta
    title "chedim/babyseat 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-30 22 → 2026-12-29 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7a4559c059d0` · [字段定义](../../DATASET.md)*
