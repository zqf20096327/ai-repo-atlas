# NVIDIA-AI-Blueprints/Retail-Agentic-Commerce

⭐ 90 · Python · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/NVIDIA-AI-Blueprints/Retail-Agentic-Commerce) · 组织维护

**面向商家的 ACP/UCP 零售代理式结账参考实现**

NVIDIA 提供的 Agentic Commerce Protocol（ACP）与 Universal Commerce Protocol（UCP）参考实现，面向商家控制的结账、支付与代理编排场景。包含商家 API（ACP/UCP 发现与 A2A）、处理代理支付的 PSP 服务、Apps SDK MCP 服务器与组件，以及基于 LangChain/LangGraph 的促销、推荐、搜索、售后消息代理，附演示 UI。默认部署使用 NVIDIA 公共 API 端点，本地 NIM 部署需 GPU。脚本采用 Apache 2.0 许可，模型与示例数据适用各自许可。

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

- 商家 API 覆盖 ACP+UCP 发现与 A2A 交互
- PSP 服务支持代理支付流
- 基于 LangChain 与 LangGraph 构建促销/推荐/搜索/售后代理
- 默认部署使用公共 NVIDIA API 端点，无需 GPU

## 适用场景

- 搭建遵循 ACP/UCP 的商家结账与支付流程
- 运行带协议与代理活动面板的零售代理演示
- 通过 MCP 服务器与组件集成 Apps SDK 交互

## 场景标签

 · 领域:电商/代理式商务基础设施

## 证据(README 行号)

> L9: A reference implementation of the Agentic Commerce Protocol (ACP) and Universal Commerce Protocol (UCP), built for m
> L20: - Commerce agents for promotion, recommendations, search, and post-purchase messaging using LangChain and LangGraph
> L84: > **Note:** These requirements apply only to self-hosted local NIM deployment. The default deployment uses public N

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-AI-Blueprints/Retail-Agentic-Commerce 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-27", "2026-11-30"]
    y-axis "stars" 80 --> 91
    line [82, 83, 81, 86, 88, 89, 90, 90]
```

2026-10-28 82 → 2026-11-30 90（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `c89138f2d785` · [字段定义](../../DATASET.md)*
