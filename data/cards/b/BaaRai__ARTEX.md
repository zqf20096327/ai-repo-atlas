# BaaRai/ARTEX

⭐ 61,754 · Go · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/BaaRai/ARTEX) · 组织维护

**自托管自主渗透测试平台，绑定可复验证据**

以 Go 编写的多智能体进攻性安全平台，自托管部署：规划器将目标拆解为意图，隔离的 Docker/Kubernetes worker 运行真实工具与确定性 Go 验证器（SQL 注入、时序差异、HTTP desync 等），发现结果绑定捕获的 HTTP 流量，导出可重放的 PoC 证据包以验证修复。支持 Web 之外的 AD/云/K8s 攻击路径图、源码与二进制分析，通过 Landlock、出口白名单与人工拦截控制执行边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可重放证据包与修复验证，判定 reproduced/not_reproduced/inconclusive 无需 LLM
- 确定性 Go 验证器覆盖 SQL 注入、竞态、HTTP desync、GraphQL、JWT/OIDC 等
- 单 Go 二进制内嵌 Next.js UI 与 PostgreSQL，模型无关（Anthropic/OpenAI/本地 Ollama）
- 每任务临时容器隔离，含 Linux Landlock、出口白名单与人工拦截

## 适用场景

- 自托管运行自主渗透测试并留存可复验证据
- 授权测试后将证据包重放验证漏洞是否已修复
- 对 AD、云、源码与二进制构建离线攻击路径图
- 通过人工拦截审批控制 Agent 的危险操作

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L9: Multi-agent offensive security built in Go. A planner breaks goals into targeted intents,
> L34: ARTEX is not a chat wrapper around a scanner. It runs a closed exploration loop over two linked

## 星数曲线

```mermaid
xychart-beta
    title "BaaRai/ARTEX 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 27732 --> 63908
    line [30746, 32172, 32803, 33389, 34253, 35814, 37080, 38323, 39462, 40541, 42175, 43177, 44888, 45957, 46657, 47461, 48676, 49670, 50659, 51528, 52604, 53589, 54789, 58039, 59578, 60894, 60894]
```

2026-12-04 30,746 → 2027-01-02 60,894（+30,148）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `030a8460a581` · [字段定义](../../DATASET.md)*
