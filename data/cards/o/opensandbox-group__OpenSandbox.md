# opensandbox-group/OpenSandbox

⭐ 18,299 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/opensandbox-group/OpenSandbox) · [官网](https://open-sandbox.ai) · 组织维护 · 中文 README

**为 AI agent 提供隔离沙箱运行时的基础设施**

OpenSandbox 在自有基础设施上为 AI 应用提供隔离环境，支持代码执行、命令运行、文件管理与浏览器/桌面操作，本地可用 Docker 启动，并可部署到 Kubernetes。架构分离生命周期编排（FastAPI 服务与 Docker/Kubernetes/Fast Sandbox 后端）、数据面执行（execd）与出站安全控制（egress 策略、Credential Vault）。提供 Python/Java/TypeScript/C#/Go SDK、osb CLI、MCP server 与可选开发者控制台。Firecracker + OverlayBD 实现高密度微虚拟机，支持快照与空闲自动暂停。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.3 天,年发版 100,142 位贡献者
- 涨星:近 1 天 **+35**(自 20261016 起算)
- 安装:pypi 包 `opensandbox` 月下载 497,515
- 平台:— · 协议:MCP

## 能力要点

- Firecracker 微虚拟机沙箱：P50 创建 65.3 ms，单 Fastlet 支持最多 800 并发 MicroVM
- 多级隔离：标准容器或 Kata/PeerPods VM 隔离运行时
- 五种语言 SDK（Python/Java/Kotlin/TS/C#/.NET/Go）、CLI 与 MCP server
- 出站网络策略与 Credential Vault，避免向沙箱暴露真实凭据

## 适用场景

- 在隔离环境中运行编码 agent（Claude Code/Gemini CLI/LangGraph 等）
- 执行模型生成代码的 Code Interpreter 与数据分析
- 为每个评测 trial 提供独立沙箱做 agent 评测
- 给 agent 提供浏览器自动化或完整桌面环境

## 场景标签

`编码 Agent` `数据分析` `模型评测` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: **Run AI agents in sandboxes on your own infrastructure.**
> L19: OpenSandbox gives AI applications isolated environments to execute code, run commands, manage files, and operate br
> L40: OpenSandbox separates **lifecycle orchestration** (FastAPI server + Docker, Kubernetes, or Fast Sandbox backends), 

## 星数曲线

```mermaid
xychart-beta
    title "opensandbox-group/OpenSandbox 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 17149 --> 18403
    line [17253, 17277, 17296, 17325, 17369, 17470, 17599, 17661, 17730, 17762, 17802, 17843, 17925, 17950, 17982, 18001, 18010, 18047, 18106, 18132, 18161, 18178, 18195, 18234, 18299, 18299]
```

2026-11-12 17,253 → 2026-12-11 18,299（+1,046）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2360c8ba2f23` · [字段定义](../../DATASET.md)*
