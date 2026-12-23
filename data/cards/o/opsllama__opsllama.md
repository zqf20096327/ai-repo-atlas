# opsllama/opsllama

⭐ 25 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/opsllama/opsllama) · [官网](https://opsllama.ai) · 组织维护

**面向 SRE 的本地模型 Kubernetes/AWS 故障诊断 CLI**

Go 编写的单二进制 CLI，供 SRE 与平台工程师排查 Kubernetes 与 AWS 事件。模型由本地 Ollama 服务提供，通过类型化只读 API 工具读取节点、工作负载、事件、指标与日志，可启用 AWS、Prometheus、Datadog、New Relic 等数据源；每次运行产出 schema 校验的报告，每条发现引用产生它的工具调用，并以 JSONL 记录审计事件。默认禁止 shell 执行与托管 LLM API，写操作（rollout restart/undo、Helm rollback）默认关闭且按命名空间限定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型驱动的工具调用调查，报告每条发现溯源到工具调用
- 仅本地 Ollama 推理，二进制内无 OpenAI/Anthropic/Gemini 客户端
- 只读工具集，禁用 os/exec 与 syscall，写操作默认关闭且命名空间限定
- 每次工具调用输出 JSONL 审计事件，支持 --audit-file

## 适用场景

- 排查 Kubernetes 命名空间内 Pod 失败等线上事件
- 在无法使用托管 LLM API 的环境中做 AI 辅助诊断
- 通过 EKS 直连参数诊断 AWS 云上集群
- 以 CronJob/Helm 方式在集群内定期巡检

## 场景标签

 · 领域:DevOps/SRE 运维工具

## 证据(README 行号)

> L5: **opsllama** is a Go CLI for SREs and platform engineers that investigates Kubernetes and AWS incidents with a local
> L28: No cluster data goes to a hosted LLM API. The model cannot run shell commands: `os/exec` and `syscall` are banned i

## 星数曲线

```mermaid
xychart-beta
    title "opsllama/opsllama 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-23"]
    y-axis "stars" 20 --> 26
    line [21, 23, 24, 25, 25]
```

2026-12-10 21 → 2026-12-23 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4d2eb5f3a39e` · [字段定义](../../DATASET.md)*
