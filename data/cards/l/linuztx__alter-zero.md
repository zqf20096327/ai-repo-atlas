# linuztx/alter-zero

⭐ 203 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**面向开发者的 Rust 终端编码 agent，兼顾安全研究与自动化**

用 Rust 编写的开源终端 AI 编码 agent，直接在项目内读取文件、编辑代码、运行命令并核对结果。核心机制包括权限模式与变更审批、任务清单与实时输出流、持久会话、子代理/技能/hooks/MCP 扩展，以及通过 /login、/model 或环境变量接入订阅、API 或本地模型服务。以单个二进制分发，主打低内存占用；无 provider 配置时仅提供离线演示。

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

- 单个 Rust 二进制，README 中给出空闲内存（RSS）基准数据
- 支持子代理、技能、生命周期 hooks 与 MCP 服务器扩展
- 权限模式、变更审批与 diff 查看的执行控制
- 支持订阅、API key、Ollama/LM Studio 本地模型及自定义 OpenAI 兼容 provider

## 适用场景

- 在终端里让 agent 定位并修复失败的测试
- 审查仓库中的安全漏洞并追踪到代码
- 自动化编写日志汇总脚本

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L36: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L42: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 170 --> 206
    line [173, 174, 175, 179, 183, 184, 185, 186, 185, 187, 188, 189, 190, 191, 193, 196, 203]
```

2026-11-20 173 → 2026-12-19 203（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d74e94d3add6` · [字段定义](../../DATASET.md)*
