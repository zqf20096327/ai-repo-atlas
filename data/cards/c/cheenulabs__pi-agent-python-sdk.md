# cheenulabs/pi-agent-python-sdk

⭐ 25 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/cheenulabs/pi-agent-python-sdk) · [官网](https://pypi.org/project/pi-agent-python-sdk/) · 组织维护

**把已安装的 Pi 编码代理作为 Python API 调用的非官方 SDK**

围绕上游 Pi 编码代理的 TypeScript/Node.js 实现提供 Python 封装（非 Python 移植），通过 `pi --mode rpc` 的 JSONL 协议以子进程方式驱动 Pi CLI。提供同步/异步客户端，支持运行提示、流式获取文本/思考/工具事件、续接与会话 fork/clone、切换模型与思考级别；另有实验性 Durable 后端支持崩溃后经幂等键恢复任务，需调用方提供 Node host，仅限 Linux/macOS。复用用户已有的 Pi 配置、凭据、工具与扩展。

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

- 同步与异步双客户端，经 stdin/stdout JSONL RPC 驱动已安装的 Pi CLI
- 流式输出文本、思考与工具事件，支持会话续接、fork 与 clone
- FakePi 测试工具可在无模型、无凭据、无 Node.js 下做脚本化测试
- 实验性 Durable 后端支持崩溃恢复与幂等提交（Linux/macOS）

## 适用场景

- 从 Python 脚本、应用或机器人中调用本地 Pi 编码代理完成任务
- 在已有事件循环的应用中以异步方式流式消费代理事件
- 在 CI 或无人值守服务中以受控配置运行代理
- 为封装 Pi 的 Python 代码编写无需真实模型的单元测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: - **Coding agent — Run Pi from scripts, apps and bots.** Prompt, stream text and
> L279:         pi --mode rpc
> L24: This unofficial community SDK reuses your Pi configuration for models and

## 星数曲线

```mermaid
xychart-beta
    title "cheenulabs/pi-agent-python-sdk 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-11-29", "2026-12-12", "2026-12-19"]
    y-axis "stars" 20 --> 26
    line [21, 22, 24, 25, 25]
```

2026-11-20 21 → 2026-12-19 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `63952f727b98` · [字段定义](../../DATASET.md)*
