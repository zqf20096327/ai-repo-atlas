# seuros/helmsman

⭐ 32 · Rust · 推送 2026-12-28 · [GitHub](https://github.com/seuros/helmsman) · 个人维护

**为 AI 编码代理按模型与环境动态提供指令的 MCP 服务器**

以 MCP 服务器与 CLI 两种形态运行的指令服务：针对不同模型能力层级（monkey/engineer/agi 三档）与环境上下文（OS、shell、可用工具），用 Jinja2 模板生成适配的指令内容，替代静态 AGENTS.md 文件。项目内置 Anthropic、OpenAI、Google 等主流模型的 tier 预配置映射，未知模型默认 engineer 档；支持项目内 .skills/ 技能发现与 helmsman.toml 配置。安装依赖 Rust 1.98+，需 cargo 编译；提供 goal gate 生命周期管理与 goal://current 资源读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按模型 tier（monkey/engineer/agi）生成差异化指令，Jinja2 模板适配上下文
- 自动检测 OS、shell 与可用工具（作者声明为 best effort）
- 同时提供 MCP 服务器模式与 CLI 直接打印模式
- 项目级 .skills/ 技能目录自动发现，`_` 前缀文件作 partials

## 适用场景

- 让同一个项目对不同能力的模型输出不同详细度的指令
- 按团队成员的操作系统与 shell 环境给出对应工具建议
- 为编码代理配置 goal gate 工作流与状态查询

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Adaptive instruction server for AI coding agents.
> L20: Helmsman serves **dynamic, context-aware instructions** via MCP (and CLI):
> L159: Helmsman is infrastructure, not a product.

## 星数曲线

```mermaid
xychart-beta
    title "seuros/helmsman 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-04 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a1bc9db549a9` · [字段定义](../../DATASET.md)*
