# x1zzdev/Xazz

⭐ 22 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/x1zzdev/Xazz) · 个人维护 · 中文 README

**Rust 编写的 AI 数据管线 DSL：编译期治理与隐私审计**

以单一 .xzz 脚本串联 Polars 预处理、Burn 深度学习编译与静态安全护栏，编译到 Typed IR 后由进程隔离的 runner 执行。编译期做 null/类型检查（line:col 诊断），执行前做 PII/密钥策略门禁（fail-closed），运行时按租户记录差分隐私 ε/δ 预算并追加 SHA-256 审计链。提供 CLI、REST API 服务器与 Visual IDE；预编译二进制覆盖 Win/Linux/macOS，也可 cargo 构建或 Docker 运行。基准数据为单机自测并附复现说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编译期 null/type 安全，错误以 line:col 在执行前报出
- Policy-as-Code 静态护栏与差分隐私预算账本（Rényi/zCDP 组合）
- SHA-256 审计链，API 可验证链条完整性
- Arrow 缓冲直接转 Burn 张量，GPU/ONNX 经 Cargo feature 可选启用

## 适用场景

- 把 CSV 数据准备到模型训练写进一个可编译、可审计的脚本
- 微调数据准备中需要 PII 检测与差分隐私预算控制
- 需要每次运行留有哈希审计记录的数据治理流程

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L12: **A Rust-based AI pipeline governance layer — safe fine-tuning data preparation, inference gates, and static securi
> L57: Xazz's position in the stack is deliberate: **AI engines are becoming commodity hardware and kernels; governance is
> L71: A fair first reaction is "this is Polars or DuckDB with extra syntax." The distinction is *what the language is res

## 星数曲线

```mermaid
xychart-beta
    title "x1zzdev/Xazz 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-12-03 21 → 2027-01-02 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a2415d32f571` · [字段定义](../../DATASET.md)*
