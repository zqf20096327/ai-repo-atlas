# TDahlmann/canpp

⭐ 97 · C · MIT · 推送 2026-11-27 · [GitHub](https://github.com/TDahlmann/canpp) · 个人维护

**面向 Windows 用户的 CAN 总线收发、仿真与分析 GUI 工具**

CAN++ 是一款免费的 Windows 桌面程序，用于接收、发送、仿真和分析 CAN Classic 与 CAN FD 总线报文，支持 *.asc/*.blf 格式 trace 的生成、导入与回放。导入 DBC/ARXML 数据库后可按符号形式显示信号并以波形图呈现。内置 C++ 编译器与 IDE，无需安装即可对 CAN 节点编程仿真；支持诊断功能（PDX 导入、故障码、测量与识别数据）。连接硬件方式包括 SuperCAN 设备、TCP/IP 自定义协议（附带 Linux SocketCan 服务端实现）及纯虚拟总线。免安装运行，路径需避免系统目录以使内置编译器工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 CAN Classic 与 CAN FD 报文的接收、发送、仿真与分析
- 导入 DBC/ARXML 后按符号显示信号并绘制波形
- 内置 C++ 编译器与 IDE，免安装即可编程仿真 CAN 行为
- 支持虚拟总线运行，无需 CAN 硬件即可使用

## 适用场景

- 无需安装即可在 Windows 上分析 *.asc/*.blf 格式的 CAN 总线报文
- 导入 DBC/ARXML 文件以符号形式和波形图查看 CAN 信号
- 通过 C++ 编程仿真 CAN 节点行为
- 经 TCP/IP 连接 Linux 设备上的 SocketCan 硬件进行总线调试

## 场景标签

 · 领域:汽车电子/嵌入式开发工具

## 证据(README 行号)

> L4: CAN++ is a free Windows program for receiving, transmitting, simulating and analyzing (*.asc, *.blf) CAN bus message
> L19: CAN++ can be just started (no installation).
> L39: - compiler and IDE integrated, no installation needed

## 星数曲线

```mermaid
xychart-beta
    title "TDahlmann/canpp 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-20"]
    y-axis "stars" 94 --> 99
    line [95, 96, 97, 98, 97, 97]
```

2026-11-21 95 → 2026-12-20 97（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ec07bed8baf3` · [字段定义](../../DATASET.md)*
