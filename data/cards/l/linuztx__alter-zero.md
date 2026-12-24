# linuztx/alter-zero

⭐ 212 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**给终端用户的 Rust 编写编码 agent，兼顾安全研究与自动化**

用 Rust 编写的开源终端 AI 编码 agent，在项目目录内读取文件、编辑代码、运行命令并检查结果；同样工具可用于网络安全研究、技术调查与日常自动化。支持订阅登录或 API key 接入多家模型服务商，也可接 Ollama/LM Studio 本地模型与任意 OpenAI 兼容后端；提供权限模式、变更审批、子 agent、技能、hooks 与 MCP 扩展。README 附与 Codex CLI、Claude Code、OpenCode 的启动/CPU/内存基准数据。安装提供脚本、npm、AUR、Docker 容器与源码编译。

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

- 单二进制 Rust 实现，README 给出与同类工具的启动/CPU/内存基准
- 多模型接入：订阅登录、API key、Ollama/LM Studio 本地、OpenAI 兼容自定义 provider
- 可扩展 subagents、skills、hooks 与 MCP servers
- 权限模式与变更审批，持久会话与内联图片

## 适用场景

- 在终端里让 agent 定位并修复失败的测试
- 审计代码仓库中的安全漏洞并追踪到具体代码
- 梳理陌生项目中认证与访问控制的实现
- 编写自动化脚本处理日志并标记重复错误

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L37: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L43: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 177 --> 209
    line [179, 183, 184, 185, 186, 185, 187, 188, 189, 190, 191, 193, 196, 203, 204, 207, 207]
```

2026-11-25 179 → 2026-12-24 207（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b5ef2de02dea` · [字段定义](../../DATASET.md)*
