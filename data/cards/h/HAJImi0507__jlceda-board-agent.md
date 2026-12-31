# HAJImi0507/jlceda-board-agent

⭐ 5 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/HAJImi0507/jlceda-board-agent) · 个人维护 · 中文 README

**首板故障反推与软硬联合诊断 Agent，面向硬件工程师**

读取嘉立创 EDA 专业版工程文件、示波器/逻辑分析仪原生 CSV、固件源码与 .elf/.map 等崩溃转储，调用 9 个只读确定性工具与 92 类故障知识库，逐轮反推漏件、虚焊、I²C 无应答、看门狗重启、HardFault 等故障，输出区分已验证/待验证/已排除的报告。支持离线确定性模式（无需 API Key）与在线模型后端，可直连嘉立创 EDA 客户端反向高亮定位器件，并以 CLI、网页诊断台与 MCP Server 四种形态运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取嘉立创 EDA 工程与 Rigol/Siglent/Tektronix 等示波器原生 CSV
- 防幻觉机制：采样密度不足时拒判，结论须绑定实测证据
- 直连嘉立创 EDA 专业版，一键反向高亮定位原理图/PCB 器件
- 提供标准 MCP Server，向 Claude Code/Cursor 等客户端暴露 11 个只读工具

## 适用场景

- 板子打样回来上电不工作，用工程文件加波形定位漏件与虚焊
- 串口乱码时对照 TX/RX 波形核算波特率并请求复测
- 崩溃地址穿透 ELF 映射定位到源码行
- 通过 MCP 在 IDE 中调用 EDA 工程解析与波形分析工具

## 场景标签

 · 领域:硬件开发/EDA 工具

## 证据(README 行号)

> L1: # 首板故障反推与软硬物理联合诊断 Agent（Board Agent）
> L38: 直接把 **嘉立创 EDA 专业版工程（`.epro`/`.epro2`/`.eprj3`/`.esch2`/`.epcb2`）** + **主流示波器/逻辑分析仪原生 CSV（Rigol / Siglent / Tektroni
> L135: Board Agent 提供零第三方依赖启动的标准 **MCP Server**（JSON-RPC 2.0 over stdio，支持换行分隔与 `Content-Length` 两种帧格式；注：仅图片 ROI 裁剪工具 `in

## 星数曲线

```mermaid
xychart-beta
    title "HAJImi0507/jlceda-board-agent 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2026-12-31 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c59870e872b2` · [字段定义](../../DATASET.md)*
