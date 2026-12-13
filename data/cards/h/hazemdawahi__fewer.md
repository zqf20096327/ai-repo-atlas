# hazemdawahi/fewer

⭐ 75 · Rust · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/hazemdawahi/fewer) · [官网](https://hazemdawahi.github.io/fewer/) · 个人维护

**Claude Code 用户的 token 节省代理：同答少耗 86% tokens**

以 Rust 编写的 CLI 代理（代理主题标签 rust），插入 Claude Code 的交互过程：预读用户提问、压缩长输出、把上下文逐字存入自有记忆供后续读取，并在 /clear 后携带上下文开新会话。提供 fewer analyze（token 用途画像）、tokens/memory/off/on/autlear 等管理命令，以及 Claude Code 插件形态（自动开新会话、工具描述裁剪）。支持 macOS/Linux/Windows，依赖 Claude Code，基准测试给出各模型下的 token 与费用对比数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拦截并改写 Claude Code 会话，自称降低 86% token 消耗
- 自带记忆存储：/clear 后新会话接续上下文
- fewer analyze 提供 30 天 token 用途分解地图
- 提供插件市场安装路径与自动 /clear 机制

## 适用场景

- 降低日常 Claude Code 编码会话的 token 消耗
- 长会话中自动开新会话并保留上下文
- 分析项目里 token 都花在哪些环节

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: ## What is Fewer?
> L26:  Each time Claude replies, it reads your whole chat again. Fewer plugs into Claude Code: it reads ahead what you as
> L91: Use Claude Code as usual, in any project: it uses Fewer by itself. These are for you:

## 星数曲线

```mermaid
xychart-beta
    title "hazemdawahi/fewer 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 4 --> 81
    line [10, 25, 33, 50, 55, 57, 62, 74, 75]
```

2026-12-02 10 → 2026-12-13 75（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a820d939498d` · [字段定义](../../DATASET.md)*
