# fy-agent/fyagent

⭐ 209 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/fy-agent/fyagent) · [官网](https://github.com/fy-agent/fyagent/releases/latest) · 组织维护 · 中文 README

**集中管理本机 AI 工具配置的桌面控制中心**

本地桌面应用，把散落在多个 AI 软件中的模型与 Provider 设置、AI 账号认证、Skills、MCP 服务、提示词和长期记忆集中管理：扫描本机已安装的 AI 软件，提供安装、更新、启动入口；写入前预览变更并在保存后检查结果。数据默认保存在本机 ~/.fyagent。提供 Windows/macOS 安装包，macOS 经 Apple 签名公证，Windows 安装包尚未 Authenticode 签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 扫描并管理多个 AI 软件（Claude Code、Codex、OpenCode 等）的配置入口
- 模型与 Provider 设置写入前预览变更、保存后检查结果
- Skills/MCP 统一安装、导入并分配给支持的软件
- 管理 OpenClaw 与 Hermes 的提示词和长期记忆文件

## 适用场景

- 在一处管理本机多个 AI 编码工具的模型与账号配置
- 为多个 AI 软件统一下发 Skills 和 MCP 服务
- 集中编辑各 AI 工具的系统提示词与记忆文件
- 安装前用校验和与构建证明核对安装包完整性

## 场景标签

 · 领域:AI 工具链/配置管理

## 证据(README 行号)

> L17: ## AI 时代的个人智能控制中心
> L19: FyAgent 面向正在使用 AI Agent、AI Worker 和智能助手的人。它把模型从哪里来、能连接哪些工具、会哪些技能、遵循什么指令、保存怎样的配置，集中到一个本地桌面应用里。
> L29: |AI 软件配置|扫描 QoderWork CN、TRAE Work CN、WorkBuddy、Grok Build、Codex、Claude Code 和 OpenCode；在支持时提供安装、更新、启动、认证和资源分配入口|

## 星数曲线

```mermaid
xychart-beta
    title "fy-agent/fyagent 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-13", "2026-12-16", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 208 --> 220
    line [218, 219, 218, 209, 210, 209, 209]
```

2026-11-28 218 → 2026-12-27 209（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `dc24acbf91c3` · [字段定义](../../DATASET.md)*
