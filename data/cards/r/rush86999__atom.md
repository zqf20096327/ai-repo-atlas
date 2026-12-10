# rush86999/atom

⭐ 914 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/rush86999/atom) · [官网](https://github.com/rush86999/atom/blob/main/docs/getting_started/quick-start.md) · 个人维护

**给企业自托管训练 AI 代理并内置治理的开源平台**

自托管、单租户的业务自动化代理平台：用户将业务规则、字段映射与文档格式指令作为可复用教学保存给代理，代理读取授权文件（如价格表、发票）生成带来源引用的计算结果与 Word/PowerPoint 交付物。治理机制包括权限、策略检查、人工审批检查点、持久审计记录、代理分级晋升（graduation）与跨重启恢复的持久化任务。需 Python 3.11–3.13 与 Node.js 20.9+，git clone 后经 make setup/dev 运行，示例流程无需云账号或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- teach-and-correct 机制：纠错可作为可复用教学保存并应用于后续任务
- 治理执行路径：人工审批检查点、策略检查与持久审计记录
- BYOK 模型接入：配置受支持的 provider 或本地 OpenAI 兼容端点
- 支持跨重启恢复的持久化任务、审批与等待

## 适用场景

- 给价格表和定价规则生成可复核的报价单
- 用发票、采购单和收货记录核对账单
- 在本地自托管运行有审批控制的业务自动化代理

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L17: Give Atom a price list and your pricing rules. It can prepare a quote you can
> L22: Teach agents how your team works, review and correct their output, and set
> L23: which actions require approval. Atom is an open-source, self-hosted platform

## 星数曲线

```mermaid
xychart-beta
    title "rush86999/atom 星数(近 8 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-12-02", "2026-12-10"]
    y-axis "stars" 911 --> 916
    line [915, 914, 915, 914, 913, 912, 913, 914]
```

2026-11-11 915 → 2026-12-10 914（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `42e94a0b323e` · [字段定义](../../DATASET.md)*
