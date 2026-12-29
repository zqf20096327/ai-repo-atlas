# lowcache/mcp-box

⭐ 16 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/lowcache/mcp-box) · 个人维护

**将 MCP 服务器隔离运行在安全 Linux 沙箱容器中的工具**

mcp-box 用 Go 编写的单二进制工具，把每个 MCP 服务器放入强隔离容器：只读根文件系统、丢弃 capabilities、受限工作区、资源限制、默认拒绝网络，仅挂载目录可写。提供 sqlite/shell/filesystem/git/fetch 等预置沙箱配置、JSON 策略文件、工具允许/拒绝/审批钩子与 JSONL 审计日志；发布带 cosign 签名、SBOM 与镜像摘要固定；支持 Podman、gVisor 等可选运行时，并提供 doctor/audit/verify 等运维命令。面向需要在本地安全运行 AI agent 工具的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 MCP 服务器运行于只读根文件系统、默认拒绝网络的沙箱容器
- 工具 allow/deny/approval 钩子与 append-only JSONL 审计日志
- 发布可验证：cosign 签名、SBOM、镜像摘要固定
- 单二进制分发，可选 Podman/gVisor 增强运行时

## 适用场景

- 安全运行来自第三方的 MCP 服务器
- 限制 AI agent 工具对宿主机文件与网络的访问
- 对 agent 工具调用做策略控制与审计留痕

## 场景标签

 · 领域:AI 基础设施/安全沙箱

## 证据(README 行号)

> L9: **Your AI agent's tools run with your permissions.** `mcp-box` puts every MCP server inside a
> L41: - **Optional stronger runtimes**: engine override via `MCP_BOX_ENGINE` (e.g. rootless Podman)

## 星数曲线

```mermaid
xychart-beta
    title "lowcache/mcp-box 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-15", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-11-30 15 → 2026-12-29 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4afc3a1fb367` · [字段定义](../../DATASET.md)*
