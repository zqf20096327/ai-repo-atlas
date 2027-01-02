# danbiocchi/hermes-vcc-engine

⭐ 66 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/danbiocchi/hermes-vcc-engine) · [官网](https://hermes-agent.nousresearch.com/docs/plugins/hermes-vcc-engine) · 个人维护

**Hermes Agent 的无 LLM 调用即时上下文压缩插件**

面向 Hermes Agent 的插件：当对话填满上下文窗口时，用固定规则而非模型调用生成压缩摘要，保留命令、退出码、错误与文件并附 [#N] 消息回链，原始消息仍由 Hermes 归档、可通过 session_search 打开。据 README 测试，压缩步骤中位数从约 488 秒降至 0.055 秒，事后事实问答正确率高于原生摘要。仅支持 Hermes 0.21.7+，依赖 Python 标准库，运行期无网络调用；在快速云端 API 场景收益有限，且不生成推理性内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则化摘要生成，压缩步骤约 0.055 秒、零模型调用
- 保留命令、退出码、错误与文件，每条附原始消息回链
- 同一输入产出相同摘要，输出确定可复现
- 运行期无网络调用与子进程，仅用 Python 标准库

## 适用场景

- 本地慢速模型跑 Hermes 长会话，避免上下文压缩时长时间等待
- 压缩后仍需记住哪些命令失败、哪些文件被改动
- 云端模型保留原生摘要、本地模型用此插件（only_local_models）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: When a Hermes Agent conversation fills its context window, Hermes stops and asks your model to summarize everything
> L21: hermes plugins install danbiocchi/hermes-vcc-engine --enable

## 星数曲线

```mermaid
xychart-beta
    title "danbiocchi/hermes-vcc-engine 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 32 --> 69
    line [35, 36, 37, 38, 39, 41, 43, 45, 48, 50, 52, 55, 60, 62, 66, 66]
```

2026-12-03 35 → 2027-01-02 66（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `0b6c0c184f12` · [字段定义](../../DATASET.md)*
