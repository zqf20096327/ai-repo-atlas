# linuztx/alter-zero

⭐ 204 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**终端编码 agent：在终端里读码、改码、调试与自动化**

用 Rust 编写的开源终端 AI 编码 agent，灵感来自 Claude Code 与 Codex CLI。它直接在项目目录内工作：读取文件、编辑代码、运行命令并检查结果，同时支持安全研究、技术调查与日常自动化。提供权限模式控制、可读 diff、任务清单、持久会话、子代理、技能、钩子与 MCP 服务器扩展机制。通过安装脚本、npm、AUR 或源码编译分发，单二进制运行，支持 Linux/macOS/Windows 及 Kali Docker 容器。未配置模型时进入离线演示模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单 Rust 二进制，README 附与其他编码 agent 的空闲内存对比数据
- 支持订阅、API key、Ollama/LM Studio 本地模型及 OpenAI 兼容自定义 provider
- 可扩展子代理、技能、生命周期钩子与 MCP 服务器
- 提供权限模式与变更审批的执行控制

## 适用场景

- 在终端里让 agent 定位并修复失败的测试
- 审查代码仓库的安全漏洞并追踪到具体代码
- 梳理陌生项目中认证与权限检查的实现
- 写脚本自动汇总日志并标记重复错误

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L37: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L43: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 171 --> 207
    line [174, 175, 179, 183, 184, 185, 186, 185, 187, 188, 189, 190, 191, 193, 196, 203, 204, 204]
```

2026-11-22 174 → 2026-12-21 204（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f60d3e174753` · [字段定义](../../DATASET.md)*
