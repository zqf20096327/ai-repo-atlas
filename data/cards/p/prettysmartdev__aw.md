# prettysmartdev/aw

⭐ 7 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/prettysmartdev/aw) · [官网](https://prettysmart.dev/agent-wasm) · 个人维护

**给开发者的模块化 agent 运行时：Wasm 沙箱组件可热插拔替换**

aw 是一个 agent harness，将 agent loop、模型客户端、工具、上下文构建、审批门等拆分为独立的 WASI 0.3 WebAssembly 组件，通过 manifest.toml 组装，可中途热替换或按序堆叠（如中间件方式包一层 model 组件实现重试/路由）。组件默认无文件、网络、环境变量和进程权限，按条目授权；shell 授权后以用户本机权限运行。面向需要自定义或替换 agent 各环节的开发者，提供 chat、run、new、test 等命令和 WIT 接口供编写 hook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 组件级沙箱与热插拔：默认不授予文件/网络/环境变量/进程权限
- manifest.toml 组装组件，同类 hook 可堆叠（重试、缓存、脱敏、路由）
- 内置 anthropic/openai 模型组件、fs/shell 工具组件、MCP 与审批门组件
- aw new/test 生成并测试 hook 组件，接口为 WIT（WASI 0.3）

## 适用场景

- 构建只允许 cargo 和 git 的编码 agent
- 用本地模型回答简单请求、难请求转强模型的分流
- 按阶段或不确定性决定是否提示用户审批的工具调用门控

## 场景标签

`Agent 框架` `编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: `aw` is an agent harness where each part (the agent loop, model client, tools, context builder, etc.) is an individu
> L40: aw's agent loop, model client, tools, context builder, approval gates, output, etc. are all WASI v0.3 components th
> L62: |`model`|calls an LLM, streams events|`aw-model-anthropic`, `aw-model-openai`, `aw-model-retry`|

## 星数曲线

```mermaid
xychart-beta
    title "prettysmartdev/aw 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 8
    line [3, 4, 6, 7, 7]
```

2026-12-17 3 → 2026-12-24 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `384867825fae` · [字段定义](../../DATASET.md)*
