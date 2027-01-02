# Acpgd11/workbuddy-claude-bridge

⭐ 11 · TypeScript · MIT · 推送 2026-09-28 · [GitHub](https://github.com/Acpgd11/workbuddy-claude-bridge) · 个人维护 · 中文 README

**把 WorkBuddy 账号额度接入 Claude Code/桌面端的本地反代网关**

在本地启动一个反向代理网关，将腾讯 WorkBuddy（CodeBuddy）桌面端的登录态转换为标准 Anthropic Messages API，使 Claude Code 与 Claude 桌面端可选用 WorkBuddy 内的模型。零外部依赖，仅 7 个 TypeScript 文件、Node 内置模块；提供 PowerShell 一键部署脚本（启动网关、写客户端配置、注册开机自启）与计划任务自愈机制，内置 16 条真机排障记录与对话式安装向导。仅支持 Windows 10/11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 登录态转 Anthropic Messages API，Claude Code/桌面端直接选用上游模型
- 零依赖：7 个 TypeScript 文件，只用 Node 内置模块，无需 npm install 与构建
- PowerShell 幂等一键部署 + 计划任务双触发器自愈（最多 5 分钟复活）
- 1M 上下文如实申报与 16 条真机排障记录

## 适用场景

- 在 Claude Code 里使用 WorkBuddy 账号内的模型额度
- 用已登录的 WorkBuddy 桌面端驱动 Claude 桌面端
- 从空白 Windows 电脑一键跑通网关部署

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: WorkBuddy（腾讯 CodeBuddy）桌面端背后有一套模型接口，但没有官方途径给 Claude Code 用。这个项目在本地起一个小网关，把 WorkBuddy 的登录态转成标准 **Anthropic Messages A
> L21: - **两种客户端都支持**：Claude 桌面端（3P gateway 模式，动态发现全部模型）+ 终端 Claude Code（经 cc-switch 接入）

## 星数曲线

```mermaid
xychart-beta
    title "Acpgd11/workbuddy-claude-bridge 星数(近 4 点)"
    x-axis ["2026-10-28", "2026-12-21", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 12
    line [4, 10, 11, 11]
```

2026-10-28 4 → 2027-01-02 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `fad331a4ea12` · [字段定义](../../DATASET.md)*
