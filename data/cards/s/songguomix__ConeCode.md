# songguomix/ConeCode

⭐ 44 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/songguomix/ConeCode) · [官网](https://github.com/songguomix/ConeCode/releases/latest) · 个人维护 · 中文 README

**面向 AI 编程 agent 的跨平台桌面工作区，带受限 RSI 自改进**

基于 Electron/React/TypeScript 的桌面 AI 编码工作区，整合多模型聊天、文件树、代码编辑器、集成终端、Git 变更审查与 worktree、浏览器预览、桌面 computer use、分层长期记忆、Image Studio、DSH 兼容插件市场和手机远程访问。定义性能力是受限、证据驱动的 RSI 模式：冻结目标向量与指标、外部验证级联、每回合仅改一个模块，并提供 4 种 agent 模式、42 个内置工具与 17 个斜杠命令。提供 Windows/macOS/Linux 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种 agent 模式（Standard/Goal/Orchestrate/RSI）
- 42 个内置工具并自动桥接 MCP 与 DSH 插件的工具
- 受限 RSI：外部 oracle 冻结指标、硬验证级联、每回合单模块
- 五层项目隔离长期记忆，支持云同步与 CJK BM25 搜索

## 适用场景

- 在一个桌面应用里完成与 AI 的编码对话、文件编辑与 Git 审查
- 对开源项目运行受限的迭代式指标改进循环
- 通过 Orchestrate 模式并行分解多个独立工作流
- 用手机远程查看和控制桌面上的 agent 任务

## 场景标签

`编码 Agent` `Agent 记忆` `GUI 自动化` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9: ConeCode is a cross-platform desktop AI coding workspace built with **Electron, React, TypeScript, Vite, Tailwind CS
> L38: RSI mode searches for a better version of the open workspace against measurable outcomes—reliability, test health, 
> L123: ConeCode equips the agent with 42 native tools (gated by active mode, plugin toggles, and security policy):

## 星数曲线

```mermaid
xychart-beta
    title "songguomix/ConeCode 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-18", "2026-12-19", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 32 --> 45
    line [33, 40, 41, 42, 44, 44]
```

2026-12-02 33 → 2026-12-31 44（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f2295f88f160` · [字段定义](../../DATASET.md)*
