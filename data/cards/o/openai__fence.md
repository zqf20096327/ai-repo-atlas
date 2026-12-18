# openai/fence

⭐ 193 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/openai/fence) · 组织维护

**GitHub Action：为 CI 作业做出站流量过滤与运行器锁定**

Fence 是一个 GitHub Action，用于 GitHub 托管 Linux 运行器的出站过滤与锁定。默认阻止未在允许清单中的出站连接、关闭无密码 sudo、默认禁用 Docker，并在作业摘要与日志中输出网络活动报告；提供 audit 模式在不阻断的情况下列出会被阻止的流量以辅助生成允许清单。仅支持 Azure/AWS 托管的 x64 Ubuntu 运行器，GCP 等不受支持平台会停止；使用时需按验证版本的完整 commit SHA 固定引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 出站连接默认阻断，允许清单支持 IPv6、自定义端口、TCP/UDP、CIDR 与主机名通配符（上限 64 条）
- audit 模式在不阻断的前提下报告将被阻止的活动并建议允许清单条目
- 阻止模式在返回地址前校验防火墙规则，并在作业生命周期内持续检查
- 作业结束后生成网络活动表与 FENCE_REPORT_JSON 报告

## 适用场景

- 限制 CI 工作流步骤向意外目的地发送数据
- 先跑 audit 模式摸清工作流所需的出站目标，再切换到阻止模式
- 在托管运行器上默认关闭 Docker 与 sudo 访问

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: A GitHub Action for egress filtering and runner lockdown.
> L29: By default, Fence:
> L130: - Supported runners must run on a reviewed Azure or AWS host. An Ubuntu label does not identify the cloud. Fence s

## 星数曲线

```mermaid
xychart-beta
    title "openai/fence 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 176 --> 194
    line [177, 180, 181, 184, 185, 186, 187, 188, 189, 192, 191, 193, 193]
```

2026-11-19 177 → 2026-12-18 193（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `fdabcf4fb1f0` · [字段定义](../../DATASET.md)*
