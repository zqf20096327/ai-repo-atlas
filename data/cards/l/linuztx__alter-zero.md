# linuztx/alter-zero

⭐ 215 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**面向开发者的终端 AI 编码 Agent，支持多模型与本地推理**

用 Rust 编写的开源终端 AI 编码 Agent，在项目目录内读取文件、编辑代码、运行命令并检查结果，另可用于安全研究、技术调查与日常自动化。模型接入支持订阅账号、API key、Ollama/LM Studio 本地服务器，以及经 providers.toml 添加的 OpenAI 兼容服务。提供权限模式、变更审阅、会话保存/恢复、子 Agent、技能、钩子与 MCP 扩展。README 附带启动时间与 CPU/内存占用对比表及复现步骤。安装方式含脚本、npm、AUR、Docker/Kali 容器与源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制终端应用，支持 Linux/macOS/Windows，含持久会话与内联图片
- 多 provider 接入：订阅登录、API key、Ollama/LM Studio 本地服务器、自定义 OpenAI 兼容服务
- 可扩展子 Agent、技能、生命周期钩子与 MCP 服务器
- README 附启动时间、空闲 CPU 与内存的基准测量及复现步骤

## 适用场景

- 在终端里让 Agent 定位测试失败原因并修复运行
- 审查代码仓库中的安全漏洞并追踪到具体代码
- 自动化编写日志汇总等日常脚本
- 用本地模型服务器在自有机器上运行编码 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L37: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L43: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud
> L185: |Provider|How you connect|Good to know|

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-31"]
    y-axis "stars" 181 --> 218
    line [184, 185, 186, 185, 187, 188, 189, 190, 191, 193, 196, 203, 204, 207, 212, 214, 215]
```

2026-12-02 184 → 2026-12-31 215（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5873a26b0f51` · [字段定义](../../DATASET.md)*
