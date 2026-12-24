# opensandbox-group/OpenSandbox

⭐ 18,609 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/opensandbox-group/OpenSandbox) · [官网](https://open-sandbox.ai) · 组织维护 · 中文 README

**在自有基础设施上给 AI agent 提供隔离沙箱运行时**

OpenSandbox 为 AI 应用提供隔离执行环境，支持运行命令、执行代码、管理文件以及运行浏览器或桌面环境；本地通过 Docker 启动，可通过统一的沙箱 API 部署到 Kubernetes。架构分为生命周期编排（FastAPI server 配 Docker/Kubernetes/Fast Sandbox 后端）、数据面执行（execd）与出站安全控制（egress 策略、Credential Vault）。提供 Python、Java/Kotlin、TypeScript、C#/.NET、Go 五种 SDK、osb CLI 与 MCP server，附 Fast Sandbox 基准数据（Firecracker MicroVM 创建延迟、并发密度、暂停恢复）。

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

- Firecracker + OverlayBD 的 Fast Sandbox 运行时，支持暂停/恢复与快照
- 多层隔离：容器、Kata VM 隔离、机密 PeerPods 运行时
- 五种语言 SDK、osb CLI、MCP server 与可选 Developer Console
- Credential Vault 通过出站 TLS 凭据注入调用外部服务而不暴露真实凭据

## 适用场景

- 让 coding agent 在隔离沙箱中编辑文件并执行命令
- 执行模型生成的代码做数据分析（Code Interpreter）
- agent 自动化浏览器操作或使用桌面/IDE 环境
- agent 评测时为每个 trial 分配独立沙箱

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Run AI agents in sandboxes on your own infrastructure.**
> L33: |**SDKs, CLI, MCP, and Console**|Integrate with Python, Java/Kotlin, TypeScript/JavaScript, C#/.NET, or Go SDKs; op
> L40: OpenSandbox separates **lifecycle orchestration** (FastAPI server + Docker, Kubernetes, or Fast Sandbox backends), 

## 星数曲线

```mermaid
xychart-beta
    title "opensandbox-group/OpenSandbox 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 17769 --> 18666
    line [17843, 17925, 17950, 17982, 18001, 18010, 18047, 18106, 18132, 18161, 18178, 18195, 18234, 18299, 18350, 18387, 18394, 18407, 18452, 18464, 18499, 18525, 18531, 18535, 18553, 18574, 18592]
```

2026-11-25 17,843 → 2026-12-24 18,592（+749）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f1e0702f62ea` · [字段定义](../../DATASET.md)*
