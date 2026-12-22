# mischasigtermans/laravel-toon-rust

⭐ 3 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mischasigtermans/laravel-toon-rust) · [官网](https://mischa.sigtermans.me/project/laravel-toon-rust) · 个人维护

**Rust 库：将数据编码为 TOON 格式以减少发送给 LLM 的 token**

实现 TOON 编码格式的 Rust crate，可将 JSON 数据编码为 token 数约为 JSON 一半的 TOON 格式，用于发送给 LLM 的数据压缩。通过 TOON v4.1 规范全部 590 个测试用例，与 PHP 版 laravel-toon 输出相同的 TOON。提供编码/解码、配置（分隔符、缩进、键别名、省略策略、日期格式等）、diff 节省量测量与 ToonResponse 响应类型，需 Rust 1.99。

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

- TOON v4.1 规范 590 个测试用例全部通过
- 支持任意 Serialize 类型编码与 decode_as 解码
- 可配置分隔符/缩进/键别名/省略策略等 10+ 选项
- diff 工具测量 token 节省量

## 适用场景

- 减少发送给 LLM 的结构化数据 token 消耗
- 在 Rust 服务中与 PHP laravel-toon 输出一致的 TOON 数据
- 按需压缩 JSON 配置以降低 API 成本

## 场景标签

 · 领域:LLM 基础设施/数据编码

## 证据(README 行号)

> L6: TOON for Laravel for Rust. TOON encodes JSON in about half the tokens, for data you send to an LLM. It passes all 59
> L15: cargo add laravel-toon-rust

## 星数曲线

```mermaid
xychart-beta
    title "mischasigtermans/laravel-toon-rust 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `bf45c7427767` · [字段定义](../../DATASET.md)*
