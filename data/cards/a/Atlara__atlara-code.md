# Atlara/atlara-code

⭐ 6 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Atlara/atlara-code) · [官网](https://atlara.ai/tools/ai-coding-agent) · 组织维护

**本地优先的 AI 编码代理：读项目、出计划、批准后执行**

基于 OpenCode 的分支，保留其 agent、桌面应用与终端界面，增加本地化能力：默认通过本机 Atlara 应用运行本地模型，代码与提示不发送云端；自带上下文窗口管理与 70% 阈值提醒。变更以可编辑计划形式先行呈现，批准后执行并运行项目的类型检查、lint 与测试。支持 /import 导入 Claude Code 或 Codex 会话，遵循 Cursor rules 与 AGENTS.md。提供 Windows/macOS 安装包，本地模型需另装 Atlara 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线默认：本地模型运行，代码与提示不上云
- 计划先行：变更经阅读、编辑、批准后才触碰文件
- 应用后自动运行项目的类型检查、lint 与测试
- 支持导入 Claude Code/Codex 会话与 Cursor rules

## 适用场景

- 在无网络或隐私敏感环境下本地运行编码代理
- 希望每次代码改动先审阅计划再执行
- 从 Claude Code/Codex 会话无缝续接工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A local-first AI coding agent. It reads your project, plans a change, and makes it once you
> L9: Atlara Code is based on OpenCode. It keeps OpenCode's
> L28: - **Plan first.** A change starts as a plan you can read, edit and approve before any file is

## 星数曲线

```mermaid
xychart-beta
    title "Atlara/atlara-code 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-16", "2027-01-02"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-09 4 → 2027-01-02 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6d887aa525d9` · [字段定义](../../DATASET.md)*
