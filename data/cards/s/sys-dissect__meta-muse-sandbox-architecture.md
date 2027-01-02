# sys-dissect/meta-muse-sandbox-architecture

⭐ 15 · Shell · MIT · 推送 2026-12-19 · [GitHub](https://github.com/sys-dissect/meta-muse-sandbox-architecture) · 个人维护

**对 Meta Muse agent 沙箱运行时的黑盒实测研究集合**

sys-dissect 系列研究之一：对 Meta 公布的 Muse Secure VM 架构（htch-runtime 工作单元）进行授权会话内的非侵入式黑盒验证与实测，覆盖三条线——沙箱与虚拟机隔离（用户命名空间、Seccomp BPF、Btrfs 压缩、合成 DNS、出口代理）、100 个二进制与 IPC 机制（hatch-multicall、spawnd、eBPF）、以及 agent 认知节奏与 Sentinel 安全机制。以白皮书、原始探测日志、数据集与复现工具形式发布，MIT 许可，附 BibTeX 引用信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 Muse 沙箱隔离边界（uid 映射、Seccomp、Btrfs overmount）的实测验证
- 合成 DNS、TLS 出口拦截代理与 AF_VSOCK 通道的运行时观测
- 100 二进制套件与 17-applet hatch-multicall 架构的静态剖析
- 三份分轨白皮书 + 原始证据日志 + 独立复现工具

## 适用场景

- 研究 agent 沙箱隔离机制的实现细节
- 了解 Meta Muse 运行时的实际系统行为
- 复现沙箱内部探测并核对证据日志

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L17: > Independent black-box verification of Meta's published Secure VM architecture, with new measurements from inside 
> L88: **sys-dissect** is an independent systems research initiative dedicated to the empirical dissection, boundary verif

## 星数曲线

```mermaid
xychart-beta
    title "sys-dissect/meta-muse-sandbox-architecture 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 16
    line [10, 11, 13, 15, 15]
```

2026-12-21 10 → 2027-01-02 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ef5148d09026` · [字段定义](../../DATASET.md)*
