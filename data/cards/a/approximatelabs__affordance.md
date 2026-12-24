# approximatelabs/affordance

⭐ 30 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/approximatelabs/affordance) · [官网](https://affordance.rs) · 组织维护

**用 TSX 编写 agent 应用的模型渲染引擎**

自称"模型的浏览器"：应用以 TSX 编写，由 Rust 引擎编译执行，将应用状态渲染为模型读取的确切 token 序列（含 chat template 应用，1,058 个模型与官方模板 ID 比对），布局后仍可见的 `<aff>` 元素即模型可调用的工具。提供 token 预算布局、持久化日志与确定性回放、多 agent 事件循环。通过 cargo 安装 CLI，可用 uvx 免安装运行；不依赖 React 或 Node。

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

- TSX 渲染输出精确 token ID，并可与官方 chat template 逐例比对
- 支持图像/音频/视频占位 token 与文件随请求发送
- 事件日志持久化、确定性回放与崩溃恢复
- 单个进程内运行多个有状态 agent 实例

## 适用场景

- 用 TSX 编写可精确控制模型输入 token 的 agent
- 需要长时间运行且可回放调试的 agent 会话
- 在 token 预算内维持长会话并保持 prompt 前缀缓存稳定

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: state; the next render shows the result. The app owns its loop, its tools and its context policy;
> L10: Affordance owns rendering, layout, effects and replay.
> L43: Affordance is not React, Node or a prompt builder. TSX is a documented subset compiled to register

## 星数曲线

```mermaid
xychart-beta
    title "approximatelabs/affordance 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-24"]
    y-axis "stars" 23 --> 31
    line [24, 27, 28, 29, 30, 30]
```

2026-11-25 24 → 2026-12-24 30（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `99514ed1cf4b` · [字段定义](../../DATASET.md)*
