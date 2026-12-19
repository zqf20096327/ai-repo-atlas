# approximatelabs/affordance

⭐ 30 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/approximatelabs/affordance) · [官网](https://affordance.rs) · 组织维护

**用 TSX 编写 agent 应用并渲染为模型精确 token 序列的引擎**

Affordance 是一个用 Rust 实现的模型浏览器/agent 应用引擎：应用以 TSX 子集编写，编译为字节码运行，渲染状态为模型读取的精确 token ID，`<aff>` 标签定义模型可调用的工具。提供 986 个模型的聊天模板一致性检查、多模态占位 token 支持、token 预算布局、确定性重放与日志持久化、单进程多有状态 agent 事件循环。不含 React/Node，无 npm resolver；当前为 v0.2 beta，Linux 为主，macOS 支持较新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- TSX 渲染为精确 token ID，986 个模型与官方聊天模板一致并有 check 命令逐例校验
- token 预算布局：截断历史、省略旧工具结果，保持 prompt 前缀稳定利于服务端缓存
- 确定性重放与有界持久化：日志化输入、崩溃恢复、逐回合重放
- 图像/音频/视频占位 token，发送至 SGLang 或聊天端点

## 适用场景

- 用 TSX 编写带工具调用与持久状态的多 agent 应用
- 需要精确控制模型所读 token 序列与聊天模板的场景
- 长时间运行 agent 的崩溃恢复与确定性重放
- 通过 OpenAI 兼容端点为模型提供超出上下文的记忆

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Affordance owns rendering, layout, effects and replay.
> L76: Then write and run a first agent, against a local model server (llama.cpp, Ollama or vLLM) or a

## 星数曲线

```mermaid
xychart-beta
    title "approximatelabs/affordance 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-19"]
    y-axis "stars" 21 --> 31
    line [22, 23, 24, 27, 28, 29, 30, 30]
```

2026-11-20 22 → 2026-12-19 30（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8d8aa57a6466` · [字段定义](../../DATASET.md)*
