# saman-mb/cuttle

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/saman-mb/cuttle) · [官网](https://github.com/saman-mb/cuttle/blob/main/docs/install.md) · 个人维护

**家庭局域网本地 LLM 编排守护进程：多机多引擎统一路由**

cuttle 是把家中多台机器组成一个本地 LLM 服务集群的 Rust 守护程序：通过 OpenAI 兼容网关提供单一地址，支持 model:"auto" 按请求路由与按需加载/空闲卸载模型；按各引擎能力分为 managed/self-managed/supervised 三种生命周期管理，提供 Rust TUI（cuttle top）与 CLI，多机节点通过配对码加入，配置集中于 cluster.yaml。安装方式为 cargo 从源码或预编译包，无 root 运行。面向在家运行本地模型的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单地址 OpenAI 兼容网关，model:"auto" 路由并带 x-served-model 标头
- 对 Ollama/vLLM/LM Studio/llama.cpp/oMLX 等引擎的分级生命周期管理（managed/self-managed/supervised）
- TUI 与 CLI 驱动，web dashboard 可选；多机节点配对码加入与能力标签调度
- 内置五个 agent skills，供编码 agent 安装/运维/排障集群

## 适用场景

- 在家庭多台机器上统一调度本地 LLM 服务
- 让多个引擎共享一个 OpenAI 兼容入口，自动按需加载卸载模型
- 用 coding agent 自动完成集群安装与运维

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13:  Local LLM orchestrator — serve every model on every machine you own at one address.
> L44: cuttle is the coordination layer: it routes each request to an engine that
> L54:  ├─ router        :4000   OpenAI-compatible · model:"auto" · streaming

## 星数曲线

```mermaid
xychart-beta
    title "saman-mb/cuttle 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cb5d76024626` · [字段定义](../../DATASET.md)*
