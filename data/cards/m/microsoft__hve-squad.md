# microsoft/hve-squad

⭐ 34 · PowerShell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/microsoft/hve-squad) · [官网](https://microsoft.github.io/hve-squad/) · 组织维护

**协调 GitHub Copilot 多智能体协作的 HVE 方法论框架**

基于 HVE 方法论的独立框架，以 GitHub Copilot 插件形式发布，用官方元数据与权威产物协调角色、工作流、门禁与项目状态。包含 Squad Coach 咨询型智能体（生成带来源引用的配置步骤手册）、面向非技术用户的可视化面板 HVE Squad Studio、成本上限准入控制与按角色路由模型（routing=）等功能；APM 包作为仓库本地回退安装方式。运行前提是 PowerShell 7+，通过 copilot 插件市场安装。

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

- Squad Coach 智能体根据已安装代码生成带来源引用的分步操作手册，只咨询不改动状态
- HVE Squad Studio 可视化画布，面向非技术用户以卡片与按钮引导流程
- 成本准入控制：cost-ceiling 参数提供已消耗核算与保守预留
- routing= 参数按角色选择模型，默认关闭

## 适用场景

- 在 Copilot 中以多智能体小队方式协作完成开发任务
- 非技术或初次使用 AI 的用户通过画布界面代替聊天语法操作
- 需要为团队任务设定模型消费上限并精确记账
- 通过 Squad Coach 获取初始化与配置指引

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8:  HVE Squad is an independent framework based on the HVE methodology. It coordinates roles,
> L10:  sources. The self-contained GitHub Copilot plugin includes the HVE Squad framework and the
> L143: Use the plugin for VS Code, Copilot CLI, and the Copilot app. Use APM only when the customization

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/hve-squad 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 22 --> 35
    line [23, 24, 25, 26, 27, 30, 31, 33, 34, 34]
```

2026-11-26 23 → 2026-12-19 34（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e0598ecc44d4` · [字段定义](../../DATASET.md)*
