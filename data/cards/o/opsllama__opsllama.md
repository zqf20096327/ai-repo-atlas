# opsllama/opsllama

⭐ 25 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/opsllama/opsllama) · [官网](https://opsllama.ai) · 组织维护

**本地模型驱动的 Kubernetes/AWS SRE 诊断 CLI**

面向 SRE 和平台工程师的 Go CLI，通过本地 Ollama 模型排查 Kubernetes 与 AWS 事件：模型只能调用类型化只读 API 工具检查节点、工作负载、事件、指标与日志，每次运行产出经 schema 校验、可追溯证据来源的报告。禁止 shell 执行，恢复类写操作（rollout restart/undo、Helm rollback）默认关闭且按命名空间限定，全部工具调用写入 JSONL 审计。仅支持 Ollama，不支持托管 LLM API；提供 Homebrew/deb/rpm/二进制/Docker/Helm 及气隙部署路径。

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

- 模型自主决定调用哪些类型化只读工具，输出 schema 校验报告并绑定证据
- 禁用 os/exec 与 syscall，模型无 shell 权限；写操作 opt-in 且命名空间限定
- JSONL 审计记录每次工具调用、目标资源与结果
- 内置 crashloop/pending/5xx/节点压力/GPU 等示例 runbook 技能

## 适用场景

- 排查 Pod CrashLoopBackOff、OOMKilled、Pending 等集群故障
- 诊断服务 5xx、节点资源压力与 GPU 调度问题
- 在气隙/内网环境中用本地模型做事件诊断
- 对发布或 Helm 升级引发的回归做排查

## 场景标签

 · 领域:DevOps/基础设施诊断

## 证据(README 行号)

> L5: **opsllama** is a Go CLI for SREs and platform engineers that investigates Kubernetes and AWS incidents with a local
> L17: What each run does:
> L229: `opsllama` works **only with Ollama**. External hosted LLM APIs (such as OpenAI, Anthropic, or Gemini) are not sup

## 星数曲线

```mermaid
xychart-beta
    title "opsllama/opsllama 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 20 --> 26
    line [21, 23, 24, 25, 25]
```

2026-12-10 21 → 2026-12-19 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `66926685c8c7` · [字段定义](../../DATASET.md)*
