# opsonduty/onduty

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/opsonduty/onduty) · [官网](https://opsonduty.github.io) · 组织维护

**为普通 Linux 服务器提供只读 AI 故障诊断的命令行工具**

单一静态二进制的 Linux 服务器诊断工具，面向没有 Kubernetes 与可观测性栈的 VPS、云主机、裸金属或 cPanel 主机。工作流程：只读采集（/proc、/sys、journald、白名单命令）→ YAML 剧本做确定性检查 → 掩码脱敏 → 可选 LLM 生成原因链与下一步建议。每条发现按 CRITICAL/WARNING/INFO 分级并引用证据编号，只建议命令从不执行。LLM 支持多家 provider，凭据走环境变量，脚本安装、无运行时依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读诊断：白名单命令、固定参数、不写不改，从不执行修复命令
- 每条发现引用证据编号 [E1]/[E2]，无证据不作断言
- 可选 LLM 汇总，数据先脱敏，支持本地模型与 --offline 完全离线
- 自带容器化基准测试：4 个发行版 39 个场景加盲测集

## 适用场景

- VPS 或云主机半夜告警时一键定位磁盘、OOM、证书等常见故障
- 没有 Prometheus/K8s 的传统主机上替代人工排查
- 配置文件打错导致服务起不来时给出出错行和证据
- 用本地模型做不出网的私有诊断

## 场景标签

 · 领域:运维/故障诊断

## 证据(README 行号)

> L14: onduty diagnoses plain Linux servers: a VPS, a cloud VM on AWS, Azure or GCP, bare metal, a cPanel host. No Kuberne
> L93: 4. **Explain** (optional): an LLM gives a verdict, the cause chain and up to three next steps, citing the same evid

## 星数曲线

```mermaid
xychart-beta
    title "opsonduty/onduty 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `725d6986ca09` · [字段定义](../../DATASET.md)*
