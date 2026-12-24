# iammrduncan/fxbot

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/iammrduncan/fxbot) · [官网](https://fxbot.sh) · 个人维护

**自托管个人 AI 助手平台：任意模型、浏览器或手机访问**

开源的自托管 AI 助手系统：每个机器人具备聊天、记忆、独立计算机（容器内 Linux）与定时任务能力。架构为 Node 服务器 + Postgres（含 pgvector），浏览器/手机 PWA 作为界面；libfx 将每个会话路由到其模型提供方。核心保持最小，其余能力（聊天室、子代理、例程、页面、权限、herdr 编码代理集成等）以插件形式添加；支持 MCP 服务器、技能与插件目录，Web 配对实现免 VPN 远程访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意模型接入：ChatGPT/Grok/OpenRouter 登录、约 30 家 API key、Ollama/LM Studio 本地模型
- 插件体系：bot 独立计算机、聊天室、子代理、定时例程、记忆（pgvector 语义搜索）
- 支持远程 MCP 服务器与 OAuth、技能（skills）机制
- Web 配对从手机直连本机，仅 STUN 握手经 fxbot.sh

## 适用场景

- 在自己的机器上运行个人 AI 助手并管理对话记忆
- 给机器人安排定时任务并让它操作独立计算机
- 多个机器人协作（聊天室、跨机器人消息）
- 接入 herdr 查看和派发编码代理任务

## 场景标签

`AI 助手` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: fxbot is AI assistants that do real work, built your way. Each one chats, remembers, works on a computer of its own,
> L11: Under the hood, one Node server and Postgres run on your machine, and the browser is the UI on desktop and mobile. 
> L42: - [x] Containers (core): podman or docker, one compose file for fxbot and its database with pgvector, and updates t

## 星数曲线

```mermaid
xychart-beta
    title "iammrduncan/fxbot 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 15 --> 43
    line [17, 18, 19, 26, 27, 29, 30, 38, 39, 40, 41, 41]
```

2026-11-25 17 → 2026-12-24 41（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `31ea864805ab` · [字段定义](../../DATASET.md)*
