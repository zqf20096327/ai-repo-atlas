# slavabars/decision-cascade

⭐ 123 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/slavabars/decision-cascade) · [官网](https://huggingface.co/slavabars/decision-cascade-packs) · 个人维护 · 中文 README

**本地决策引擎：类型化校准决策，大模型仅在需要时介入**

本地运行的开源决策引擎：将状态编码为特征，由决策头返回类型化、概率化且校准的输出（Noul 是/否、Choice 选选项、Score 打分），不做文本生成。提供 cheap→strong 级联升级（按成本表决定何时调用更强模型）、温度缩放校准（ECE/Brier 指标）、SystemOne /v1/systemone 协议、MCP 服务器与 Python SDK，支持 SFT/RLCD 训练自有决策头，权重包从 Hugging Face 下载并哈希校验。定位为控制与透明的开源引擎：开箱决策头未训练，有意义的质量需自有标注或已发布权重包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型化校准输出：Noul/Choice/Score 三种决策头，返回经验证的概率分布
- cheap→strong 级联：11-18% 升级率换取精度提升，成本表可按 USD 计价
- 温度缩放校准：AG News ECE 从 0.144 降至 0.024
- MCP 服务器（decide/feedback/capabilities/calibrate 工具）与 CLI 工具链

## 适用场景

- 需要可验证、可校准概率输出的决策场景
- 本地/私有化部署，数据不出机器
- 用 10-50 条标注样本构建领域决策头
- 为 AI agent 提供快速离散决策接口

## 场景标签

`Agent 框架` `模型训练` · 领域:Agent 开发

## 证据(README 行号)

> L22: A local, machine-native decision engine in the spirit of **Jev (TypeSafe AI)** — open source, running entirely on y
> L24: Instead of asking an LLM to generate an answer, the model **decides**: a state becomes features, and decision heads
> L45: - MCP: `decision mcp --stdio`, tools `capabilities`, `decide`, `feedback`, `calibrate` — `docs/en/mcp.md`.

## 星数曲线

```mermaid
xychart-beta
    title "slavabars/decision-cascade 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 14 --> 135
    line [83, 24, 125, 123, 123]
```

2026-11-19 83 → 2026-12-18 123（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `733c175c9318` · [字段定义](../../DATASET.md)*
