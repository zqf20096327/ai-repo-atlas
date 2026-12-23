# linuztx/alter-zero

⭐ 207 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**Rust 编写的终端 AI 编码代理，兼顾网络安全与自动化**

以单个 Rust 二进制运行的终端 agent：在项目内读取文件、编辑代码、执行命令并检查结果，默认聚焦编码任务，也可用于安全研究、技术调查与日常自动化。提供权限模式、变更审批、任务清单、持久会话、子代理/技能/钩子/MCP 扩展机制。模型来源支持订阅、API key、Ollama/LM Studio 本地服务及任意 OpenAI 兼容 provider；未配置模型时提供离线演示模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 Rust 实现，支持 Linux/macOS/Windows 原生构建
- 可扩展子代理、技能、生命周期钩子与 MCP 服务器
- 支持 Ollama/LM Studio 本地模型及自定义 OpenAI 兼容 provider（providers.toml）
- 提供 Kali Linux 容器镜像用于安全研究场景

## 适用场景

- 在终端中让 agent 定位测试失败原因并修复
- 审查仓库安全漏洞并将发现追溯到代码
- 追踪并讲解项目中的认证流程
- 编写脚本汇总日志并标记重复错误

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L37: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L43: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud
> L185: |Provider|How you connect|Good to know|

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 172 --> 210
    line [175, 179, 183, 184, 185, 186, 185, 187, 188, 189, 190, 191, 193, 196, 203, 204, 207, 207]
```

2026-11-24 175 → 2026-12-23 207（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3890499527d4` · [字段定义](../../DATASET.md)*
