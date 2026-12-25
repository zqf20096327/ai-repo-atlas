# damianvtran/local-operator

⭐ 234 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/damianvtran/local-operator) · [官网](https://local-operator.com) · 个人维护

**在本机托管与调度协作 AI agent 的开源运行时**

Local Operator 是运行于本机的 agent 运行时：托管、监督并连接多个 agent 会话，支持 manager 委派受工具限制的 subagent、跨仓库会话互发消息、定时唤醒与后台任务持久运行。提供桌面应用、终端 UI（Textual）、手机 Web 中继与浏览器扩展四种入口。登录已有的 ChatGPT/Claude/Kimi 等订阅账号或填 API key 即可使用，也支持 LM Studio/Ollama 等本地服务端；MIT 许可。原生移动 App 尚在开发、未上架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 组织化 agent：subagent 并行、角色工具边界、可嵌套团队
- 跨会话消息（lop send）与多设备 P2P mesh（lop network）
- 订阅账号登录与账号轮换池、模型 fallback 链
- 桌面端浏览器面板、文件画布与命令面板

## 适用场景

- 在个人电脑上组成多 agent 团队分工完成编码/评审任务
- 让 agent 在后台定时跟进任务、关掉终端后继续运行
- 通过手机中继远程查看和操控家中机器上的 agent 会话

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Local Operator** is the runtime that hosts, supervises and connects your
> L18: draws on the ChatGPT, Claude, Kimi, Grok, Z.AI and Qwen subscriptions you
> L68: and local server (LM Studio, Ollama, vLLM, llama.cpp). After sign-in **Aida**,

## 星数曲线

```mermaid
xychart-beta
    title "damianvtran/local-operator 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 228 --> 237
    line [229, 231, 232, 234, 235, 234, 235, 236, 235, 234, 234]
```

2026-11-26 229 → 2026-12-25 234（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9f0aca848acd` · [字段定义](../../DATASET.md)*
