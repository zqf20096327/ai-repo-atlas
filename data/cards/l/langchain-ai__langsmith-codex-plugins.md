# langchain-ai/langsmith-codex-plugins

⭐ 16 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/langchain-ai/langsmith-codex-plugins) · [官网](https://langchain.com) · 组织维护

**给 OpenAI Codex 加 LangSmith 追踪的插件：记录 agent 行为**

面向 OpenAI Codex 的 LangSmith 插件，通过 hooks 把每轮对话、模型调用、工具调用、shell 命令、子代理线程等上传到 LangSmith 以便查看 agent 实际执行过程。支持个人安装（Codex 插件市场）、组织级分发（marketplace 导入与 managed file 锁定配置）、npm 包用于 Codex 运行时之外的场景（CI/沙箱）。含多种认证方式、多目的地 replicas、会话静音与上传前密钥脱敏机制。要求 Codex 0.153.4+ 与 LangSmith 账户；macOS 自带构建，Windows/Linux 需 Node.js 22+。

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

- 追踪模型调用、工具调用、shell 命令、子代理线程及 token 用量
- 组织管理员可经 marketplace 批量安装并用 managed file 锁定设置
- 上传前默认剥离 API 密钥、JWT、PEM 等密钥模式
- 支持静音会话仅上传结构、replicas 多目的地发送

## 适用场景

- 在 LangSmith 中查看 Codex agent 每轮的工具调用与执行轨迹
- 企业统一为团队配置 Codex 追踪并集中管理项目归属
- CI 或沙箱环境中的 Codex 运行数据上传到 LangSmith

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Sends your Codex turns, tool calls and subagent threads to LangSmith so you can see what the agent actually did.
> L27: **You also need to trust the plugin's hooks** with `/hooks` or when Codex's plugin UI asks. Nothing traces until yo

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-codex-plugins 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-11-30 15 → 2026-12-29 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `875e77049a0c` · [字段定义](../../DATASET.md)*
