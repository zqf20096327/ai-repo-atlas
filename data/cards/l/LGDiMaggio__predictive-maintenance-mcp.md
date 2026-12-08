# LGDiMaggio/predictive-maintenance-mcp

⭐ 126 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/LGDiMaggio/predictive-maintenance-mcp) · [官网](https://lgdimaggio.github.io/predictive-maintenance-mcp/) · 个人维护

**把 LLM 变成可靠性工程师的条件监测振动诊断助手的 MCP 服务器**

开源 MCP 服务器，为可靠性工程师提供基于证据的机械振动诊断：载荷信号后在包络谱中比对特征故障频率与噪声底，引用 ISO 20816-3 给出严重度分区，生成 HTML/Word 诊断报告；核心设计为'服务器不作猜测'——故障指认须有频谱证据，报告的判定措辞由服务器而非模型生成。提供 48 个本地运行的 MCP 端点（44 工具+4 提示），含异常检测训练、资产健康台账、CWRU 盲测基准，另以 Claude Code 插件形式提供 9 个技能。最终判断权留给工程师。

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

- 48 个本地 MCP 端点，诊断证据引用 ISO 20816-3
- 附 CWRU 数据集盲测基准，结果由 CI 防漂移
- 资产健康台账记录测量史并与健康基线对比
- Claude Code 插件含 9 技能、2 agent、3 命令

## 适用场景

- 用自然语言对轴承振动信号做故障检测与严重度评估
- 在健康基线上训练异常检测器并筛查新信号
- 跟踪设备自参考时刻以来的指标变化
- 为管理层生成 HTML/Word 诊断报告

## 场景标签

 · 领域:工业物联网/设备状态监测

## 证据(README 行号)

> L14: An open-source MCP server that turns LLMs into condition monitoring assistants for reliability engineers. Its core 
> L36: The AI doesn't guess: it calls **48 specialized MCP endpoints** (44 tools + 4 prompts) running locally on your mach
> L91: > **Other clients**: the manual setup in INSTALL.md shows the server entry that Claude Desktop uses. For Claude Cod

## 星数曲线

```mermaid
xychart-beta
    title "LGDiMaggio/predictive-maintenance-mcp 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-18", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 109 --> 126
    line [110, 113, 114, 117, 118, 119, 120, 121, 122, 124, 125, 125]
```

2026-11-08 110 → 2026-12-08 125（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4ee5e0aee698` · [字段定义](../../DATASET.md)*
