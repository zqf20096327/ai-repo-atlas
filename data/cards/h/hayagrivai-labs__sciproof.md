# hayagrivai-labs/sciproof

⭐ 13 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/hayagrivai-labs/sciproof) · [官网](https://hayagrivai-labs.github.io/sciproof/) · 组织维护

**为科研计算实验生成可机器验证的证据清单的工具**

面向科研人员的可复现性 CLI：一次记录实验的输入、输出、命令与环境，生成 JSON 证据清单，之后用 SHA-256 校验完整性，或通过显式 --rerun 重新执行并以声明的 rtol/atol 容差比对数值输出，给出 PASS/FAIL/INCONCLUSIVE 判定。零运行时依赖、本地优先、离线可用；支持 LaTeX 数值导出、签名、策略检查、GitHub Action 与 MCP 服务器接入 AI 编码代理。明确不承诺跨硬件位级复现，也不判定科学有效性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记录实验生成证据清单，verify 输出带 basis 的 PASS/FAIL/INCONCLUSIVE 判定
- 重执行验证需 --rerun 显式确认，数值比对支持 rtol/atol 容差
- sciproof mcp 提供只读 MCP 服务器，供 Claude/Cursor 等编码代理读取证据
- 导出 LaTeX、in-toto、OpenLineage、Zenodo、HuggingFace model-card 等多种格式

## 适用场景

- 论文投稿前验证实验表格和图对应的代码与数据是否可复现
- 会议 artifact evaluation 时让审稿人一条命令重跑验证
- CI 中对科学软件做回归测试与数值容差比对
- 防止论文中的基准数字与实验记录漂移

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L18: > **Status: 0.8.0.** Small, local-first, offline, zero runtime dependencies. Listed in Awesome Reproducible Researc
> L20: > 🤖 **Connect AI Agents (MCP):** Run `sciproof mcp` to stop Claude, Cursor, and coding agents from hallucinating be
> L45: SciProof is a lightweight way to verify that a computational experiment's recorded files and

## 星数曲线

```mermaid
xychart-beta
    title "hayagrivai-labs/sciproof 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `a21de7e16429` · [字段定义](../../DATASET.md)*
