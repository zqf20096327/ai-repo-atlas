# opensandbox-group/OpenSandbox

⭐ 18,001 · Go · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/opensandbox-group/OpenSandbox) · [官网](https://open-sandbox.ai) · 组织维护 · 中文 README

**在自有基础设施上为 AI agent 提供隔离沙箱运行环境**

OpenSandbox 为 AI 应用提供隔离环境，用于执行代码、运行命令、管理文件以及操作浏览器或桌面：本地以 Docker 启动，可部署到 Kubernetes，通过统一的沙箱生命周期 API 管理。基于 Firecracker + OverlayBD 的 Fast Sandbox 运行时支持毫秒级创建 MicroVM、每 Fastlet 数百个并发沙箱及暂停/恢复。提供 Python/Java/JS/C#/Go 多语言 SDK、`osb` CLI、MCP server、网络出入站控制与 Credential Vault。运行前提为本机 Docker 与 Python 3.10+。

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

- 统一沙箱 API：本地 Docker 起步，Kubernetes 部署，支持资源池与批量创建（评测/RL 场景）
- Firecracker + OverlayBD 沙箱运行时，官方标注 P50 创建耗时 65.3 ms、每 Fastlet 至多 800 个并发 MicroVM、支持内存+磁盘暂停/恢复
- 五种语言 SDK（Python/Java/JS/C#/Go）+ osb CLI + MCP server 接入
- 出站网络按沙箱策略控制，Credential Vault 使 agent 调外部服务不暴露真实凭据

## 适用场景

- 让编码 agent（如 Claude Code）在隔离环境中编辑文件、执行命令
- 执行模型生成的代码并做数据分析（Code Interpreter）
- 为 agent 评测或 RL 训练提供逐 trial 隔离的沙箱
- 让 agent 自动化浏览器交互或操作桌面环境

## 场景标签

`编码 Agent` `模型评测` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: **Run AI agents in sandboxes on your own infrastructure.**
> L20: OpenSandbox gives AI applications isolated environments to execute code, run commands, manage files, and operate br
> L33: |**SDKs, CLI, and MCP**|Integrate with Python, Java/Kotlin, TypeScript/JavaScript, C#/.NET, or Go SDKs. Use `osb` f

## 星数曲线

```mermaid
xychart-beta
    title "opensandbox-group/OpenSandbox 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 15944 --> 18188
    line [16192, 16207, 16240, 16265, 16305, 16336, 16358, 16131, 16665, 17137, 17198, 17253, 17277, 17296, 17325, 17369, 17470, 17599, 17661, 17730, 17762, 17802, 17843, 17925, 17950, 17982, 18001]
```

2026-10-27 16,192 → 2026-11-29 18,001（+1,809）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cb1cc6cf09b2` · [字段定义](../../DATASET.md)*
