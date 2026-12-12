# zeek-flowmeter/zeek-flowmeter

⭐ 62 · Zeek · MIT · 推送 2026-12-11 · [GitHub](https://github.com/zeek-flowmeter/zeek-flowmeter) · 组织维护

**为 Zeek 跟踪的每条连接生成 CICFlowMeter 风格流量特征**

以 Zeek 脚本包形式实现的流特征计算器：对 Zeek 跟踪的每条连接输出包含包计数与大小、头/载荷字节数、到达间隔、TCP 标志计数、子流、批量传输、活跃/空闲时段、TCP 窗口等特征的 flowmeter.log，与 conn.log 通过 uid 关联。源于 CICFlowMeter 的移植，增删了部分特征并改变流切分逻辑（不按超时拆分长连接）。安装依赖 Zeek 8.0.5 及以上，支持 zkg 包管理器、本地克隆或手动复制三种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 Zeek 跟踪的全部连接生成特征：IPv4/IPv6、TCP/UDP/ICMP 及隧道内层连接
- 通过 uid 与 conn.log 及其他 Zeek 日志逐行关联
- 提供 subflow/active_timeout/bulk 等可在 local.zeek 重定义的参数
- 特征表格标注与 CICFlowMeter 的对应关系（有无）

## 适用场景

- 为不检查载荷的流量分类模型准备训练特征
- 对 pcap 抓包离线提取双向流统计指标
- 将 CICFlowMeter 特征流程接入 Zeek 日志分析管道

## 场景标签

 · 领域:网络安全/流量分析

## 证据(README 行号)

> L3: FlowMeter computes flow features for every connection Zeek tracks and writes them to `flowmeter.log`. It started as 
> L5: The features cover layer 3 and 4: packet counts and sizes, header and payload sizes, inter-arrival times, TCP flags,

## 星数曲线

```mermaid
xychart-beta
    title "zeek-flowmeter/zeek-flowmeter 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 61 --> 63
    line [62, 62]
```

2026-12-10 62 → 2026-12-12 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `c13cbf42f342` · [字段定义](../../DATASET.md)*
