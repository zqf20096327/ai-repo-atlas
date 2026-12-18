# yagobski/agentleak

⭐ 170 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/yagobski/agentleak) · [官网](https://www.agentleak.org) · 个人维护

**为 LLM Agent 与多 Agent 系统做隐私泄露检测的测试工具**

提供 Python SDK、CLI 与 MCP 工具，审计 Agent 执行轨迹中 8 类通道（工具调用、共享内存、Agent 间消息、日志、生成文件等）的敏感数据泄露。内置 9 个检测器（6 个正则/词典常开），可识别 base64/ROT13/拆分等编码泄露，输出 AgentRisk 风险指数、脱敏报告与泄露路径。核心本地运行、无需 LLM 与网络；可选 Presidio NER 与自带 key 的 LLM judge。支持 pytest 标记、GitHub Action、SARIF 与 PR 评论等 CI 门禁，并带本地 Web 平台。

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

- 审计 8 类执行通道并输出确定性 AgentRisk 风险指数（[0,1]，闭式计算）
- 9 个检测器覆盖 PII、密钥、医疗、财务、HR 数据及编码/拆分泄露
- 491 个内置场景与 62 个红队插件 ID，附 ASR/ELR/CLR 指标
- pytest 标记、GitHub Action、SARIF 与 MCP 工具接入 CI 与编码 Agent

## 适用场景

- 在 CI 中为 Agent 项目设置隐私泄露门禁
- 审计 Agent 执行轨迹，找出通过内存、日志、工具调用泄露的敏感数据
- 让编码 Agent 通过 MCP 自测并修复隐私问题
- 对 promptfoo/garak/PyRIT 等工具的输出做逐通道评分

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L7:  Privacy testing for LLM agents and multi-agent systems
> L38: AgentLeak audits the **whole execution trace**, channel by channel, and tells you
> L106: |**CI gate**|Declarative privacy policy, GitHub Action, SARIF, sticky PR comment, baselines.|

## 星数曲线

```mermaid
xychart-beta
    title "yagobski/agentleak 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 189
    line [11, 173, 172, 173, 172, 171, 170]
```

2026-11-19 11 → 2026-12-18 170（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `00e1460c2ff5` · [字段定义](../../DATASET.md)*
