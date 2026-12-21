# zeek-flowmeter/zeek-flowmeter

⭐ 62 · Zeek · MIT · 推送 2026-12-11 · [GitHub](https://github.com/zeek-flowmeter/zeek-flowmeter) · 组织维护

**Zeek 插件：为每条连接计算 CICFlowMeter 风格的流特征**

以 Zeek 脚本包形式提供的流特征提取工具：对 Zeek 跟踪的每条连接计算三层/四层特征（包计数与大小、头与载荷字节数、到达间隔、TCP 标志、子流、bulk 传输、活跃/空闲时段、TCP 窗口），写入 flowmeter.log，每行对应 conn.log 的一条记录，以 uid 可与其他 Zeek 日志连接。特征面向不检查载荷的流量分类模型。需 Zeek 8.0.5 以上，经 zkg 包管理器安装或手动复制脚本目录，用 zeek -r 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条 conn.log 连接对应一行特征，按 uid 与其他 Zeek 日志连接
- 覆盖 IPv4/IPv6、TCP/UDP/ICMP 及 Zeek 解封装的隧道内连接
- 特征集源自 CICFlowMeter 移植，并新增部分特征、去除重复项
- 参数可在 local.zeek 中重定义（子流、bulk、活跃/空闲阈值）

## 适用场景

- 从 pcap 抓包生成特征用于训练流量分类模型
- 对不检查载荷的场景做加密流量行为分析
- 将流特征与 Zeek 其他日志做联合分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: FlowMeter computes flow features for every connection Zeek tracks and writes them to `flowmeter.log`. It started as 
> L5: The features cover layer 3 and 4: packet counts and sizes, header and payload sizes, inter-arrival times, TCP flags,

## 星数曲线

```mermaid
xychart-beta
    title "zeek-flowmeter/zeek-flowmeter 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-21"]
    y-axis "stars" 61 --> 63
    line [62, 62]
```

2026-12-10 62 → 2026-12-21 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `62756e8875eb` · [字段定义](../../DATASET.md)*
