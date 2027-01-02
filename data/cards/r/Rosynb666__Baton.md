# Rosynb666/Baton

⭐ 14 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Rosynb666/Baton) · [官网](https://github.com/Rosynb666/Baton/releases/latest) · 个人维护 · 中文 README

**给 AI 编码 Agent 用的本地工作流画布：worktree 改码、跑测试、人工审 Diff**

本地运行的 Agent 编排工作台：以 React Flow 画布连接 11 类节点（任务输入、领域模型、代码沙盒、人工检查点等），支持按测试退出码/正则/JSON 字段路由分支、带批注打回与按节点续跑（BLAKE3 缓存）。核心场景是让 Codex/Claude Code CLI 在独立 Git worktree 改代码、跑测试，用户审阅 Diff 后应用到主工作区。工作流与历史存于本机 SQLite，接入源 API Key 写入系统钥匙串，提供便携包与源码构建两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Git worktree 隔离执行 + Diff 人工审核后应用/回滚
- 按退出码、正则或 JSON 字段做条件路由与受控修复循环（重试次数+预算上限熔断）
- 11 类节点可视化编排，支持 A/B 模型竞技场与子工作流复用
- 本地优先：SQLite 存储、钥匙串存密钥、导出 JSON 自动脱敏

## 适用场景

- 让 Codex/Claude Code 在独立 worktree 修 bug，审 Diff 后合入主工作区
- 按测试结果自动编排修复循环，超预算转人工审核
- 多模型接力完成产品策划/研发/科研工作流并可断点续跑

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Baton 是本地运行的工作流画布。你可以把命令行 Agent、测试命令和人工审批连起来，按测试结果走不同分支，也可以附带意见打回指定步骤。
> L58: - **本地工作台**。便携包内置浏览器界面，工作流和运行历史默认保存在本机 SQLite。支持接入模型 API、本机 Agent 和 MCP 工具。

## 星数曲线

```mermaid
xychart-beta
    title "Rosynb666/Baton 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ca7fb9a7f376` · [字段定义](../../DATASET.md)*
