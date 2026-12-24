# cookit001/riksu

⭐ 5 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/cookit001/riksu) · [官网](https://cookit001.github.io/riksu/) · 个人维护

**给 AI agent 编写者做的编译期安全语言与运行时**

Riksu 是面向自主 AI agent 的静态检查型编程语言与编译器：用户编写 .rk 格式的 agent 规格，编译器按 5 条安全法则（能力白名单、预算上限、破坏性操作人工确认、污点边界、密钥遏制）做编译期校验，并生成可直接 eject 的 TypeScript 与 riksu/runtime 配套运行时，另输出 A2A agent.json 与签名 attestation。编译器本体为零依赖 Rust，提供 WASM 离线 Playground、npm/npx、Cargo、Docker 四种获取途径，配套 riksu.lock 的 SHA-256 MCP 工具钉选与 trace 重放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 条编译期安全法则：能力、预算、破坏性门、污点边界、密钥遏制
- 零依赖 Rust 编译器编译为 WASM，离线 Playground 可运行
- riksu.lock MCP 工具钉选与 SHA-256 篡改检测，防供应链漂移
- 生成可 eject 的 TypeScript 与签名 attestation，支持 trace 确定性重放

## 适用场景

- 编译期阻断提示注入导致的污点数据流入写/破坏性工具
- 为 agent 循环设置 max_cost/max_steps 预算上限防止失控
- 钉选 MCP 工具版本并检测 lockfile 篡改
- 要求破坏性 MCP 调用前必须有 require_human 确认

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Riksu** (*Akkadian: binding treaty*) is a statically-checked, security-first programming language and compiler for
> L24: 1. **Law 1 - Capability Law:** Calling any MCP tool function not explicitly listed in `uses [...]` fails compilatio

## 星数曲线

```mermaid
xychart-beta
    title "cookit001/riksu 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-21 4 → 2026-12-24 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6ec439a988ff` · [字段定义](../../DATASET.md)*
