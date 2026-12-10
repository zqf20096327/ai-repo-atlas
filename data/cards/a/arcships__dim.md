# arcships/dim

⭐ 682 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/arcships/dim) · [官网](https://dimagent.com) · 组织维护

**事件驱动时间线+全插件运行时的通用 agent 范式 CLI**

以事件驱动 Timeline 连接 agent 的感知与行动，运行时完全由插件构成，插件可用 Rust、TypeScript 或 Python 编写并在会话内自写工具后热加载。支持分支并行调查、只读权限模式与进程隔离，通过 Aimux 连接 OpenAI/Anthropic/Gemini 及兼容端点，兼容 ACP 与 MCP 协议。提供 npm alpha 包、nightly 独立安装器与源码构建；贡献开发需 rustup 安装 Rust 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 会话内让 agent 自写 TypeScript 插件并热加载调用
- 事件驱动 Timeline：分支提交事实、订阅方接续处理、重启可恢复状态
- 子分支继承父分支历史并共享工作区，两条线索并行推进
- 只读模式拒绝文件写入与 shell 命令，项目自带插件默认禁用

## 适用场景

- 在代码仓库中做只读调查并让 agent 分支交叉验证测试覆盖
- 为 agent 增加跨语言插件扩展其动作能力
- 通过 ACP 客户端或 Web 工作区接入托管会话

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Dim is a paradigm for general-purpose agents that grow into the environments they inhabit.**
> L11: An event-driven Timeline connects what an agent senses to what it does next. The runtime is built entirely from plu
> L56: |Model providers|Aimux connects the harness to OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, Gemin

## 星数曲线

```mermaid
xychart-beta
    title "arcships/dim 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10"]
    y-axis "stars" 679 --> 683
    line [680, 681, 682]
```

2026-12-05 680 → 2026-12-10 682（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `79875c7af916` · [字段定义](../../DATASET.md)*
