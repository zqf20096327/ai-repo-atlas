# oficcejo/alphapilot

⭐ 15 · Python · 推送 2026-12-03 · [GitHub](https://github.com/oficcejo/alphapilot) · [官网](https://discord.gg/jk4mnW53gK) · 个人维护 · 中文 README

**面向 OKX 交易所的 AI 量化交易研究平台：自动挖掘因子并支持实盘**

面向 OKX 交易所的量化研究与交易平台，覆盖数据下载、离线因子挖掘、回测验证与实盘交易。因子挖掘采用 REINFORCE 策略梯度与 Looped Transformer，从 81 个因果特征和 79 个算子中搜索公式序列；Reef 模块基于 OKX 账单对齐构建实盘轨迹，经遗传变异生成候选策略并通过 5 重门禁评估后原子替换上线。默认 paper 模拟盘，实盘需显式开启 live 并配置 API 凭证；README 声明不保证收益、不构成投资建议。提供 FastAPI Web 平台与 Docker 部署，训练强制 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- REINFORCE + Looped Transformer 自动搜索特征+算子因子公式
- 多因子组合融合与截面 Z-Score 标准化
- OKX v5 WebSocket 行情/持仓实时推送与自动重连
- Reef 自进化闭环：因果归因、5 重门禁、零停机原子交付

## 适用场景

- 在 OKX 上研究并回测自动挖掘的 Alpha 因子策略
- 以模拟盘模式验证策略后再分级开启实盘交易
- 基于实盘轨迹持续进化并热替换在线策略

## 场景标签

`金融量化` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L5: **OKX AlphaPilot** 是一个面向 OKX 交易所的独立量化研究与自进化交易平台。它基于强化学习（REINFORCE）+ Looped Transformer 架构，自动搜索由 **81 个因果特征**和 **79 个
> L43: - **强化学习搜索**：REINFORCE 策略梯度 + Actor-Critic baseline，搜索 8-token 公式序列
> L146: ### 4. Docker 部署（推荐）

## 星数曲线

```mermaid
xychart-beta
    title "oficcejo/alphapilot 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-07", "2026-12-25", "2026-12-29"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-11-30 12 → 2026-12-29 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `13a526799bf5` · [字段定义](../../DATASET.md)*
