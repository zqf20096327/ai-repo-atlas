# linuztx/alter-zero

⭐ 214 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**终端里的编码 agent：读写调试代码并支持安全研究与自动化**

用 Rust 编写的开源终端 AI 编码 agent，可直接在项目内读取文件、编辑、运行命令并检查结果；同样可用于安全研究、技术调查与日常自动化。以单个二进制提供，内存占用与常驻 CPU 指标在仓库内的自建基准中给出测量与复现步骤。通过 /login 与 /model 连接订阅服务、API 提供商或本地模型服务器，支持权限模式审批、子 agent、技能、hooks 与 MCP 服务器扩展；未配置提供商时进入离线演示模式。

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

- 单 Rust 二进制，支持 Linux/macOS/Windows 原生构建与 WSL
- 13 类模型接入方式，含 Ollama/LM Studio 本地模型与 OpenAI 兼容自定义 provider
- 权限模式、变更审批、任务清单与实时命令输出
- 可扩展子 agent、技能、生命周期 hooks 与 MCP 服务器

## 适用场景

- 让 agent 定位并修复失败的测试并运行相关测试
- 对仓库做安全漏洞审查并追溯到代码
- 梳理陌生项目中认证与访问控制的实现
- 自动编写日志汇总与错误标记脚本

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L37: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L43: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud
> L137: 2. Run **`/model`** to choose a model. Alter Zero remembers your selection for this directory.

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 181 --> 217
    line [184, 185, 186, 185, 187, 188, 189, 190, 191, 193, 196, 203, 204, 207, 212, 214]
```

2026-11-27 184 → 2026-12-26 214（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ffab2fa36044` · [字段定义](../../DATASET.md)*
