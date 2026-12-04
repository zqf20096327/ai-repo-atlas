# LGDiMaggio/predictive-maintenance-mcp

⭐ 122 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/LGDiMaggio/predictive-maintenance-mcp) · [官网](https://lgdimaggio.github.io/predictive-maintenance-mcp/) · 个人维护

**给可靠性工程师的振动诊断 MCP 服务器：让 AI 给出有证据的故障诊断**

以 MCP 服务器形式运行的开源项目，将振动信号分析能力接入 LLM 客户端（如 Claude Desktop）：提供 48 个本地端点（44 工具+4 提示），覆盖包络谱故障频率匹配、ISO 20816-3 严重度分区、HTML/Word 诊断报告、异常检测训练与资产健康台账。设计上服务器拒绝猜测——故障指示须有频谱证据，评价性措辞由服务器而非模型生成，最终判断留给工程师。数据本地处理，不离开用户基础设施。另提供含 9 个技能的 Claude Code 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个本地 MCP 端点（44 工具 + 4 提示），signal_id 贯穿加载到报告
- 严重度结论引用 ISO 20816-3，报告措辞由服务器生成而非模型即兴
- 在 CWRU 公开数据集上提供可复现的盲测基准，CI 守护结果一致性
- 本地追加式资产健康台账，对比健康基线报告指标变化

## 适用场景

- 用自然语言让 AI 检查轴承振动信号并生成诊断报告
- 在健康基线数据上训练异常检测器并标记新信号异常
- 从设备手册 PDF 提取轴承参数并核对特征故障频率
- 按资产维度追踪机器状态相对参考基线的变化

## 场景标签

 · 领域:工业设备/预测性维护

## 证据(README 行号)

> L14: An open-source MCP server that turns LLMs into condition monitoring assistants for reliability engineers. Its core 
> L36: The AI doesn't guess: it calls **48 specialized MCP endpoints** (44 tools + 4 prompts) running locally on your mach

## 星数曲线

```mermaid
xychart-beta
    title "LGDiMaggio/predictive-maintenance-mcp 星数(近 13 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-18", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 105 --> 123
    line [106, 107, 106, 110, 113, 114, 117, 118, 119, 120, 121, 122, 122]
```

2026-11-01 106 → 2026-12-04 122（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `efc729b92343` · [字段定义](../../DATASET.md)*
