# linuztx/alter-zero

⭐ 207 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**给终端用户的 Rust 轻量编码 agent，兼顾安全研究与自动化**

用 Rust 编写的开源终端 AI 编码 agent：在项目目录内读取文件、编辑代码、运行命令并检查结果，以权限模式与审批提示控制执行，支持子 agent、技能、hooks 与 MCP 服务器扩展。定位为 Claude Code 与 Codex CLI 的灵感之作，主场景为编码与调试，也适用于安全漏洞排查、技术调查和日常自动化。提供 install.sh/PowerShell/npm/AUR/源码及 Kali Docker 容器多种安装方式，单个二进制，支持持久会话与内联图片。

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

- Rust 单二进制终端 agent，README 给出启动 19ms、空闲内存约 12 MiB 的基准数据
- 支持订阅/API key/本地模型（Ollama、LM Studio）及 OpenAI 兼容自定义 provider 接入
- 可扩展子 agent、技能、生命周期 hooks 与 MCP 服务器
- 提供 Kali Linux 容器运行方式，面向安全研究场景

## 适用场景

- 定位并修复失败的测试，跑通相关测试套件
- 审查仓库安全漏洞并追踪到代码位置
- 追踪项目中鉴权流程并解释访问检查逻辑
- 编写脚本汇总日志并标记重复错误

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L37: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L43: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud
> L183: Connect to a supported subscription service, API provider, or local model server. Use `/login` to connect and `/mo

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cf385fe7cf71` · [字段定义](../../DATASET.md)*
