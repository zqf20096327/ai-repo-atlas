# opensandbox-group/OpenSandbox

⭐ 18,010 · Go · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/opensandbox-group/OpenSandbox) · [官网](https://open-sandbox.ai) · 组织维护 · 中文 README

**面向 AI agent 的自托管沙箱运行时：隔离执行代码与命令**

在自有基础设施上运行 AI agent 的沙箱平台：提供隔离环境供 agent 执行代码、运行命令、管理文件、操作浏览器或桌面，支持本地 Docker 启动并部署到 Kubernetes。架构分生命周期编排（FastAPI 服务器）、数据面执行（execd）与出站安全控制（egress 策略、Credential Vault）。提供 Firecracker MicroVM 快速沙箱后端、多语言 SDK（Python/Java/TS/C#/Go）、osb CLI、MCP 服务器及可选开发者控制台，运行时需 Docker，Python SDK 需 Python 3.10+。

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

- 本地 Docker 启动、Kubernetes 部署的统一沙箱生命周期 API
- Firecracker + OverlayBD 快速沙箱后端，支持快照与空闲自动暂停
- Python/Java/TS/C#/Go 五种语言 SDK、osb CLI 与 MCP 服务器
- 出站网络策略与 Credential Vault 凭据注入

## 适用场景

- 为 coding agent 提供隔离的代码执行环境
- 运行模型生成代码做数据分析
- 让 agent 自动化浏览器交互或使用桌面/IDE 环境
- 每个试用独立沙箱运行 agent 评测

## 场景标签

`编码 Agent` `数据分析` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L17: **Run AI agents in sandboxes on your own infrastructure.**
> L19: OpenSandbox gives AI applications isolated environments to execute code, run commands, manage files, and operate br
> L33: |**SDKs, CLI, MCP, and Console**|Integrate with Python, Java/Kotlin, TypeScript/JavaScript, C#/.NET, or Go SDKs; op

## 星数曲线

```mermaid
xychart-beta
    title "opensandbox-group/OpenSandbox 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 15944 --> 18197
    line [16207, 16240, 16265, 16305, 16336, 16358, 16131, 16665, 17137, 17198, 17253, 17277, 17296, 17325, 17369, 17470, 17599, 17661, 17730, 17762, 17802, 17843, 17925, 17950, 17982, 18001, 18010]
```

2026-10-28 16,207 → 2026-11-30 18,010（+1,803）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `11597e49fd3e` · [字段定义](../../DATASET.md)*
