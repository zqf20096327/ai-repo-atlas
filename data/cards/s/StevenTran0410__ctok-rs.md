# StevenTran0410/ctok-rs

⭐ 7 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/StevenTran0410/ctok-rs) · [官网](https://pypi.org/project/ctok-rs/) · 个人维护

**离线 Claude token 计数器：Rust 实现的 Python/Rust 库，无需 API key**

sanderland/ctok 的非官方 Rust 移植，以 Python（Pyo3）与 Rust crate 双形态提供离线 Claude token 计数：输入文本与 Claude 版本（v3/v4.7/v4.8 三族），返回与 ctok 1.4.0 一致的计数结果，不调用 Anthropic API、不联网。计数管线以 Rust 编译，多线程批处理可利用全部核心；零运行时依赖、内嵌词表。仅移植计数功能，tokenize/pieces/witness 及 CLI 未移植，compat 模块可将其委托给上游 ctok。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线计数 Claude token，与 ctok 1.4.0 逐字节一致（语料、fuzz 与全部 Unicode 码点验证）
- Rust 编译计数管线，多线程批处理（threads=0 使用全部核心）
- 提供 ctok_rs.compat 模块镜像 ctok 签名，可作计数导入的替换
- Python abi3 预编译 wheel 覆盖 Linux/Windows/macOS，零运行时依赖

## 适用场景

- 离线估算文本的 Claude token 数而无需 API key
- 在无法联网或预算受限环境下做批量 token 计数
- 将现有 ctok 计数代码切换到兼容导入路径

## 场景标签

 · 领域:LLM 基础设施/tokenizer 工具

## 证据(README 行号)

> L26: `ctok-rs` is an offline Claude token counter and tokenizer for Python and Rust: you give it text and a Claude versi
> L41: pip install ctok-rs

## 星数曲线

```mermaid
xychart-beta
    title "StevenTran0410/ctok-rs 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-14", "2026-12-17", "2026-12-23"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-07 5 → 2026-12-23 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e0c711c31e15` · [字段定义](../../DATASET.md)*
