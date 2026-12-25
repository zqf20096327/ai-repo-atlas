# cheenulabs/pi-agent-python-sdk

⭐ 25 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/cheenulabs/pi-agent-python-sdk) · [官网](https://pypi.org/project/pi-agent-python-sdk/) · 组织维护

**把已安装的 Pi 编码 Agent 封装为 Python API 的 SDK**

围绕上游 Pi 编码 Agent（TypeScript/Node.js 实现）提供的非官方社区 Python SDK，提供带类型的同步与异步客户端：从 Python 脚本、应用和机器人中提交 prompt、流式接收文本/思考/工具事件、续接或分叉会话、切换模型与思考级别。通信走 Pi CLI 的 `pi --mode rpc` JSONL 协议子进程，复用用户已有的 Pi 配置、凭证、工具与扩展；另含实验性 Pi Durable 后端（幂等提交、崩溃恢复，仅 Linux/macOS）。前置要求 Python 3.11+、Node.js 22.19+、Pi CLI 0.85.1+，模型与凭证需先在 Pi CLI 中配置。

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

- 同步 PiClient 与异步 AsyncPiClient，支持 run/stream/prompt 多种接口
- 复用 Pi CLI 已有配置、凭证、工具、扩展与会话，非 Python 移植
- AgentConfig+headless_args 支持无头/无人值守运行与临时配置隔离
- FakePi 测试工具可脱离模型、凭证、Node.js 与网络做脚本化测试

## 适用场景

- 在 Python 脚本、服务或 CI 中调用已安装的 Pi 编码 Agent
- 为基于 Pi 的对话构建机器人并流式接收工具事件
- 需要崩溃恢复与幂等提交的长时 Agent 任务（实验性 Durable）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: - **Coding agent — Run Pi from scripts, apps and bots.** Prompt, stream text and
> L24: This unofficial community SDK reuses your Pi configuration for models and
> L279:         pi --mode rpc

## 星数曲线

```mermaid
xychart-beta
    title "cheenulabs/pi-agent-python-sdk 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-12", "2026-12-25"]
    y-axis "stars" 20 --> 26
    line [21, 22, 24, 25, 25]
```

2026-11-26 21 → 2026-12-25 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `1cae33321ddc` · [字段定义](../../DATASET.md)*
