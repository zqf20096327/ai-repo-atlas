# opsllama/opsllama

⭐ 27 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/opsllama/opsllama) · [官网](https://opsllama.ai) · 组织维护

**SRE 用本地模型排查 Kubernetes/AWS 故障的 CLI 诊断代理**

面向 SRE 与平台工程师的 Go CLI，通过 Ollama/vLLM/llama.cpp 服务本地或自托管模型，调查 Kubernetes 与 AWS 事件：以类型化只读工具读取节点、工作负载、事件、指标、日志及可选的 Prometheus/Datadog/New Relic 数据，输出带证据引用、经 schema 校验的报告，并写 JSONL 审计事件。二进制内无托管 LLM API 客户端，模型无 shell 权限；恢复写操作默认关闭且限定命名空间。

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

- 模型驱动的调查循环，每次运行输出引用工具调用的 schema 校验报告
- 二进制内不接入 OpenAI/Anthropic/Gemini 等托管 LLM API（CI 强制检查）
- 禁止 os/exec 与 syscall，写操作默认关闭且命名空间受限
- 提供 doctor 自检、JSONL 审计与 Helm/CronJob 集群部署

## 适用场景

- 排查命名空间内 Pod 反复重启/崩溃的原因
- EKS/GKE/AKS 云集群的只读事件调查
- 本地推理环境下的 K8s 告警初诊与证据留存

## 场景标签

 · 领域:DevOps/SRE 运维工具

## 证据(README 行号)

> L5: **opsllama** is a Go CLI for SREs and platform engineers that investigates Kubernetes and AWS incidents with a local
> L28: No cluster data goes to a hosted LLM API. The model cannot run shell commands: `os/exec` and `syscall` are banned i
> L167: - The model drives the investigation. Analyzer-first tools such as k8sgpt scan the cluster with built-in checks an

## 星数曲线

```mermaid
xychart-beta
    title "opsllama/opsllama 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 20 --> 28
    line [21, 23, 24, 25, 26, 27, 27]
```

2026-12-10 21 → 2027-01-02 27（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `afc346972595` · [字段定义](../../DATASET.md)*
