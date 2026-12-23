# x1zzdev/Xazz

⭐ 21 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/x1zzdev/Xazz) · 个人维护 · 中文 README

**Rust 编写的 AI 数据管道 DSL：预处理+训练+隐私治理一脚本**

Xazz 提供一种 .xzz DSL 与 Rust 编译器，将 Polars 预处理、Burn 深度学习编译与静态安全护栏合入单个脚本。脚本先编译为 Typed IR，在执行前完成 null/类型静态检查与策略门（PII/密钥暴露拦截、fail-closed），运行时按租户 ε/δ 账本做差分隐私预算管理，每次运行追加 SHA-256 审计链。安装提供预编译二进制、源码 cargo 构建与 Docker 浏览器演示；CLI 默认英文诊断，可选 GPU/ONNX 后端为 Cargo feature。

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

- 编译期 null/类型安全（Option<T>），错误以 line:col 报出
- Policy-as-Code 静态护栏：PII/密钥/敏感聚合拦截，fail-closed
- 差分隐私 ε/δ 预算账本（basic/Rényi/zCDP 组合）与 SHA-256 审计链
- Arrow 直接缓冲交接 Burn 张量，进程隔离的 xazz-runner

## 适用场景

- 编写带隐私预算与审计要求的微调数据准备管道
- 在训练前静态拦截类型错误与 PII 泄露
- 用 .xzz 脚本从 CSV 到 Burn 训练一站式执行
- 通过 Visual IDE 可视化搭建并审查管道运行凭据

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L12: **A Rust-based AI pipeline governance layer — safe fine-tuning data preparation, inference gates, and static securi
> L57: Xazz's position in the stack is deliberate: **AI engines are becoming commodity hardware and kernels; governance is
> L67: Xazz is not a wrapper around existing libraries. The parser, AST, static type checker, typed IR, lowering, and DL c

## 星数曲线

```mermaid
xychart-beta
    title "x1zzdev/Xazz 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-24 21 → 2026-12-23 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7537fd1b5c0b` · [字段定义](../../DATASET.md)*
