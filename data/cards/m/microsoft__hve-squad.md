# microsoft/hve-squad

⭐ 36 · PowerShell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/microsoft/hve-squad) · [官网](https://microsoft.github.io/hve-squad/) · 组织维护

**基于 HVE 方法论协调 GitHub Copilot 多 agent 工作的框架**

作为 GitHub Copilot 插件分发，按 HVE 方法论协调 roles、workflows、gates 与项目状态，依赖权威来源的官方元数据与制品。用户只接触三个 agent（Squad Coach、Coordinator、Federation Coordinator），其余角色由 coordinator 派发；提供 Squad Coach 顾问（只读代码与文档、给出带出处的 runbook）、HVE Squad Studio 可视化面板（面向非技术用户的卡片式流程）、团队经验沉淀（私有/项目/SharePoint/Azure Blob 等存储）及效率基准脚本。运行需 PowerShell 7+；另提供 APM 仓库本地回退安装与独立的 MCP/MAF 宿主仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个入口 agent：Squad Coach（只读建议）、Squad Coordinator、Squad Federation Coordinator
- HVE Squad Studio 卡片式可视化面板，随插件自动装入 Copilot App
- 团队学习机制：运行结束一次性询问保存位置，后续运行读取相关经验
- 自带效率基准脚本，记录文档质量、验收与耗时/消耗

## 适用场景

- 在 VS Code / Copilot CLI / Copilot App 中以多 agent 流程推进软件项目
- 非技术或初次使用 AI 的用户通过可视化面板引导完成任务
- 在多个团队/仓库间做 squad 联邦初始化与 promote
- 以基准脚本对比不同分支的效率与合规指标

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8:  HVE Squad is an independent framework based on the HVE methodology. It coordinates roles,
> L10:  sources. The self-contained GitHub Copilot plugin includes the HVE Squad framework and the
> L62: You select only three agents: **Squad Coach**, **Squad Coordinator**, and **Squad Federation Coordinator**.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/hve-squad 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 26 --> 37
    line [27, 30, 31, 33, 34, 35, 36, 36]
```

2026-12-03 27 → 2027-01-02 36（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `fa5f4a971412` · [字段定义](../../DATASET.md)*
