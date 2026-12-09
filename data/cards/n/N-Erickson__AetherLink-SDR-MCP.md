# N-Erickson/AetherLink-SDR-MCP

⭐ 33 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/N-Erickson/AetherLink-SDR-MCP) · 个人维护

**面向 Claude/LLM 的 SDR MCP 服务器：自然语言控制 RTL-SDR/HackRF**

通过 Model Context Protocol 将软件定义无线电暴露给 Claude Desktop 等 MCP 客户端，共提供 34 个工具：ADS-B 飞机跟踪、POCSAG 寻呼解码、AIS 船舶跟踪、Meteor-M 气象卫星成像、ISM 频段设备解码、频谱分析、FM/AM 录音与卫星过境预测。首个 RTL-SDR 自动打开，接收位置自动检测；POCSAG 与 AIS 为内置 Python 解码器，ADS-B/ISM/卫星解码调用 dump1090、rtl_433、SatDump 等外部程序。运行需系统级 RTL-SDR 驱动，支持 RTL-SDR、HackRF One、Nooelec E4000 三种硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34 个 MCP 工具覆盖频谱分析、协议解码与录音
- ADS-B、AIS、POCSAG、Meteor-M LRPT、ISM 频段解码
- 首个 RTL-SDR 自动连接，接收位置自动检测
- 提供 mock 模式（AETHERLINK_MOCK_SDR=1）支持无硬件测试

## 适用场景

- 用自然语言询问当前头顶有哪些飞机
- 跟踪附近水域船舶的 AIS 位置报告
- 接收 Meteor-M 气象卫星图像
- 扫描 433/315 MHz ISM 频段传感器设备

## 场景标签

 · 领域:软件定义无线电/物联网

## 证据(README 行号)

> L7: Control Software Defined Radios and decode radio protocols through an AI-friendly Model Context Protocol interface.
> L18: - **MCP Integration**: Seamless integration with Claude Desktop and other MCP clients
> L20: - **34 MCP Tools**: Complete SDR control through natural language

## 星数曲线

```mermaid
xychart-beta
    title "N-Erickson/AetherLink-SDR-MCP 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-16", "2026-12-09"]
    y-axis "stars" 30 --> 34
    line [31, 33, 33]
```

2026-11-10 31 → 2026-12-09 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0c9cd13e5fb3` · [字段定义](../../DATASET.md)*
