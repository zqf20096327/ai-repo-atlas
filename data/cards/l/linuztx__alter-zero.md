# linuztx/alter-zero

⭐ 215 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**面向终端开发者的轻量 Rust 终端编码 Agent**

以 Rust 编写的开源终端 AI 编码 Agent，灵感来自 Claude Code 与 Codex CLI：在项目目录内读取文件、修改代码、运行命令并核对结果，也可用于安全研究、技术调查与日常自动化。单二进制设计，提供持久会话、内联图片与键盘操作；支持权限模式、变更审查与任务清单。通过订阅、API key 或本地模型服务接入模型，并可配置子 Agent、技能、hooks 与 MCP 服务器。未配置模型时提供离线脚本演示。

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

- 单个 Rust 二进制，README 基准给出启动、空闲 CPU 与内存数据
- 支持订阅登录、API key 与本地模型（Ollama/LM Studio）接入
- 可扩展子 Agent、技能、生命周期 hooks 与 MCP 服务器
- 提供 Kali Linux 容器运行方式

## 适用场景

- 让 Agent 在终端里定位并修复失败的测试
- 审查仓库中的安全漏洞并给出修复建议
- 在容器化环境中做安全研究与调查
- 让 Agent 编写日志汇总与报错标记脚本

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L37: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L43: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud
> L189: |Provider|How you connect|Good to know|

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 181 --> 218
    line [184, 185, 186, 185, 187, 188, 189, 190, 191, 193, 196, 203, 204, 207, 212, 214, 215, 215]
```

2026-12-03 184 → 2027-01-01 215（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2a2711ebbb20` · [字段定义](../../DATASET.md)*
