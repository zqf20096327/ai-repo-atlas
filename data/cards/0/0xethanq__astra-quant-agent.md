# 0xethanq/astra-quant-agent

⭐ 438 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://okx.astraquant.top) · 个人维护 · 中文 README

**自托管 OKX 永续合约 AI 量化决策与执行终端**

自托管部署在 OKX USDT 永续合约（V5 API）上的算法交易与运营系统：前端为只读公开工作站（权益遥测、K 线叠加、AI 决策时间线、CoT 审计、交易台账），后端为治理型管理面（AI 助手只读诊断、Key-Value Diff 提案、应用前快照与一键回滚、62 项 fail-closed 风险门、多席位模型委员会、模块化提示词）。核心分析为确定性 Python 微观结构流程，LLM 推理为可选；通过 Docker Compose 部署，版本走 manifest 校验的稳定发布轨。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 62 项 fail-closed 风险门与保守/平衡/激进风险预设
- AI 配置变更以 Diff 提案暂存，带应用前快照与一键回滚
- 反过拟合评估：Deflated Sharpe、CSCV PBO、块自助法置信区间
- 零 LLM 跟随者的跨所共享信号总线

## 适用场景

- 自托管运行 OKX 永续合约的量化决策与执行终端
- 在回测工作台做组合策略回放与过拟合检验
- 通过 AI 助手只读检查持仓、风险冲突与决策链路
- 在 Claude Code/Cursor 等环境中接入交易技能查询与下单

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: **AstraQuant** is a self-hosted algorithmic trading and operations system built natively for **OKX USDT-Margined Pe
> L93: |Runtime|**Docker + Docker Compose** (image bundles Node 26 + Python 3.14), plus host **Python 3** to run the setup
> L95: |LLM credentials|OpenAI-compatible `LLM_API_KEY` (wizard presets: DeepSeek / OpenRouter / OpenAI / SiliconFlow / Cu

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 424 --> 439
    line [425, 426, 427, 429, 430, 431, 432, 433, 432, 433, 434, 435, 434, 433, 434, 436, 437, 438, 438]
```

2026-11-27 425 → 2026-12-26 438（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `37c54453f769` · [字段定义](../../DATASET.md)*
