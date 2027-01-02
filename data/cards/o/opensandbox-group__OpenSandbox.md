# opensandbox-group/OpenSandbox

⭐ 18,741 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/opensandbox-group/OpenSandbox) · [官网](https://open-sandbox.ai) · 组织维护 · 中文 README

**在自有基础设施上为 AI Agent 提供隔离沙箱运行时**

OpenSandbox 为 AI 应用提供隔离执行环境，支持代码执行、命令运行、文件管理及浏览器/桌面操作，本地以 Docker 启动、可通过 Kubernetes 部署，由统一沙箱 API 编排生命周期。架构分为生命周期编排（FastAPI server + Docker/Kubernetes/Fast Sandbox 后端）、数据面执行（execd）与出站安全控制（egress 策略与 Credential Vault）。提供 Python、Java/Kotlin、TypeScript、C#/.NET、Go 五种 SDK，另有 osb CLI 与 MCP server。Fast Sandbox 模式基于 Firecracker MicroVM，README 给出创建延迟与并发密度的基准数字；标准容器与 VM 隔离运行时（Kata、PeerPods）可选。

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

- 统一沙箱 API：本地 Docker 起步，Kubernetes 扩展
- Firecracker + OverlayBD 快速沙箱：65.3 ms P50 创建、每 Fastlet 至多 800 并发 MicroVM
- 五种语言 SDK、osb CLI、MCP server 与可选 Developer Console
- 出站网络策略与 Credential Vault 凭据注入

## 适用场景

- 在隔离环境中运行 coding agent 执行文件编辑与命令
- 为 agent 提供代码解释器执行模型生成的代码
- 为 agent 评测提供每 trial 独立沙箱
- 让 agent 安全调用外部服务而不暴露真实凭据

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L17: **Run AI agents in sandboxes on your own infrastructure.**
> L19: OpenSandbox gives AI applications isolated environments to execute code, run commands, manage files, and operate br
> L33: |**SDKs, CLI, MCP, and Console**|Integrate with Python, Java/Kotlin, TypeScript/JavaScript, C#/.NET, or Go SDKs; op

## 星数曲线

```mermaid
xychart-beta
    title "opensandbox-group/OpenSandbox 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18074 --> 18778
    line [18132, 18161, 18178, 18195, 18234, 18299, 18350, 18387, 18394, 18407, 18452, 18464, 18499, 18525, 18531, 18535, 18553, 18574, 18592, 18609, 18620, 18633, 18645, 18689, 18709, 18720, 18720]
```

2026-12-04 18,132 → 2027-01-02 18,720（+588）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b5c2860ae18b` · [字段定义](../../DATASET.md)*
