# Keven-Crick/hardwire

⭐ 284 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Keven-Crick/hardwire) · [官网](https://kevencrick.com/p/hardwire/) · 个人维护

**本地 AI 代理电子工作台：从库存零件规划接线、写固件并烧录**

在本机运行的 AI agent 电子工作台：用户把订单、收据、表格、照片投入聊天，代理整理出零件库存（Hardware Explorer），用已有零件规划 3D 接线、编写固件并烧录到真实或虚拟板卡（Arduino、Pico、ESP32 等），提供虚拟板仿真、I2C/SPI/串口/PWM 逻辑分析、电压电流测量、KiCad 原理图、打印外壳与购物清单。通过 MCP 向 Claude Code、Codex、Cursor、Grok Build、VS Code 等代理开放工具。当前为 alpha 状态，README 用状态表区分真实板卡测试与仿真运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从订单/收据/照片建立零件库存并按库存规划电路
- 虚拟 Arduino/Pico/ESP32 板运行与真实板相同的固件镜像
- Causal Logic Analyzer 将总线故障回溯到用户源码行
- 通过 MCP 把工具开放给外部 agent 客户端

## 适用场景

- 只用家里已有的零件，让 agent 从一句话做出成品电路
- 没有板卡时在浏览器内虚拟板上测试固件
- 排查 I2C/SPI 传感器无响应并定位到代码行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Say what you want to build. The AI agent you already use picks the parts, wires them in 3D, writes the firmware, f
> L27: - **Use it from your own agent.** Claude Code, Codex, Cursor, Grok Build and VS Code get its tools over MCP, with t
> L101: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "Keven-Crick/hardwire 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 310
    line [19, 247, 284, 284]
```

2026-12-30 19 → 2027-01-02 284（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `72bd08c59f3b` · [字段定义](../../DATASET.md)*
