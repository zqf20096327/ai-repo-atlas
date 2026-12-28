# linuztx/alter-zero

⭐ 214 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**Rust 终端编码 agent：读写调试代码兼做安全与自动化**

开源终端 AI 编码 agent，用 Rust 编写，灵感来自 Claude Code 与 Codex CLI。直接在项目内读取文件、修改代码、运行命令并检查结果；也可用于安全研究、技术调查与日常自动化。提供权限模式、变更审查与任务清单等可控执行机制，支持子 agent、技能、hooks 与 MCP 扩展。跨 Linux/macOS/Windows 提供 SHA-256 校验的安装脚本、npm 包、AUR、Docker/Kali 容器镜像与源码构建路径。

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

- 单个 Rust 二进制，附自身启动/空闲 CPU/内存基准数据与复现步骤
- 内置 16+ 模型接入通道（订阅、API key、本地 Ollama/LM Studio），可经 TOML 添加 OpenAI 兼容 provider
- 支持权限模式、变更审批、会话保存/恢复/回退与 CI 脚本化
- 可扩展子 agent、技能、生命周期 hooks 与 MCP server

## 适用场景

- 在终端里让 agent 定位失败测试的根因并修复
- 对代码仓库做安全漏洞排查并追溯到具体代码
- 梳理陌生项目中认证与访问控制的实现
- 用自然语言生成日志汇总/告警类自动化脚本

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L37: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L43: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud
> L185: |Provider|How you connect|Good to know|

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 181 --> 217
    line [184, 185, 186, 185, 187, 188, 189, 190, 191, 193, 196, 203, 204, 207, 212, 214, 214]
```

2026-11-29 184 → 2026-12-28 214（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c1f8f9a30b2f` · [字段定义](../../DATASET.md)*
