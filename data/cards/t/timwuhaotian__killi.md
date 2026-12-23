# timwuhaotian/killi

⭐ 59 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/timwuhaotian/killi) · [官网](https://timwuhaotian.github.io/killi/) · 个人维护

**给终端开发者的 Rust 单二进制 AI 编码代理**

用 Rust 编写的终端 AI 编码代理，以单个原生二进制分发（macOS arm64 与 Linux x64/arm64），无运行时依赖。读取代码、执行命令、编辑文件，默认不做逐条审批，以 /undo 与 git 作为回退手段。机制上固定系统提示与工具列表、历史只追加，使 70–90% 输入 token 命中供应商提示缓存。支持 MCP、子代理、plan 模式、skills、hooks 与 AGENTS.md。无 Windows 与 Intel Mac 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制分发，8.8–11.5 MB，无运行时安装
- 固定提示与工具列表以命中供应商 prompt cache
- 子代理与 swarm（最多 128 个）、plan 模式、MCP、skills、hooks
- 多会话互相感知：killi card/send/tasks/cancel

## 适用场景

- 在终端中让代理读代码、改文件、跑测试
- 用模板批量拆分任务并行处理（swarm）
- 在配额或缓存成本敏感的工作流里复用提示缓存

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **killi is a fast, tiny, free and open-source AI coding agent for your terminal**, written in
> L13: Anthropic-compatible or OpenAI Responses LLM, including ChatGPT subscriptions. It supports MCP
> L164: killi is a fast, tiny, open-source AI coding agent for the terminal, written in Rust. It ships as one native binar

## 星数曲线

```mermaid
xychart-beta
    title "timwuhaotian/killi 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 54 --> 60
    line [55, 56, 57, 58, 59, 59]
```

2026-11-24 55 → 2026-12-23 59（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `c82cf4b98c59` · [字段定义](../../DATASET.md)*
