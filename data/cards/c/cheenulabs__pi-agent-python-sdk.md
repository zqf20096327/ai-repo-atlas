# cheenulabs/pi-agent-python-sdk

⭐ 25 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/cheenulabs/pi-agent-python-sdk) · [官网](https://pypi.org/project/pi-agent-python-sdk/) · 组织维护

**把已安装的 Pi 编码代理封装为 Python API 使用的 SDK**

非官方社区 SDK，通过 Pi CLI 的 `pi --mode rpc` JSONL 协议以子进程方式从 Python 运行 Pi 编码代理：提供带类型标注的同步/异步客户端，支持提交 prompt、流式接收文本/thinking/工具事件、延续或 fork 会话、切换模型与 thinking 级别。要求 Python 3.11+、Node.js 22.19+、Pi CLI 0.85.1+，模型与凭据沿用 Pi CLI 已有配置。另含实验性的 Pi Durable 后端（崩溃恢复、幂等提交，仅 Linux/macOS）与无模型的 FakePi 测试组件。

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

- 同步与异步客户端，流式接收文本、thinking 与工具事件
- 会话延续、resume/fork/clone 与中途控制（切模型、设 thinking 级别）
- 复用已安装 Pi CLI 的配置、工具、扩展与会话
- FakePi 支持无模型/无凭据/无网络的脚本化测试

## 适用场景

- 在脚本、应用或 bot 中从 Python 调用已装好的 Pi 编码代理
- 为 CI 或无人值守服务以受控配置运行代理
- 测试中用脚本化假回复替代真实模型调用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: - **Coding agent — Run Pi from scripts, apps and bots.** Prompt, stream text and
> L24: This unofficial community SDK reuses your Pi configuration for models and
> L27: Both backends run upstream Pi's original TypeScript/Node.js code. This package

## 星数曲线

```mermaid
xychart-beta
    title "cheenulabs/pi-agent-python-sdk 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-12", "2027-01-02"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-04 24 → 2027-01-02 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `95f0cfc1674c` · [字段定义](../../DATASET.md)*
