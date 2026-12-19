# moellere/WireStudio

⭐ 29 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/moellere/WireStudio) · [官网](https://wirestudio.io) · 个人维护

**为 ESP32/ESP8266 设备提供 AI Agent 驱动的硬件设计工具**

以单一 design.json（板卡+元件+连接）为输入，生成引脚分配、电气校验、多框架固件（ESPHome/Tasmota/WLED/LoRaWAN/Meshtastic/CircuitPython/MicroPython）、ASCII 接线图、KiCad 原理图与 PCB、JLCPCB 打样包和 OpenSCAD 外壳。可通过 Web UI、内置 agent 或任意 MCP 客户端驱动；MCP 服务器在 Claude Code/Desktop 下操作。含子电路、库存 BOM 核对替换、远程工作台刷写。v1.4.3 发布于 PyPI，部署支持 Docker/Kubernetes，未与 ESPHome 项目关联。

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

- 单一 design.json 驱动固件、原理图、PCB、外壳、BOM 全部产物
- CSP 求解器分配引脚，校验 boot-strap/ADC2-WiFi/电压冲突
- 内置 agent 与 MCP 服务器，可从 Claude Code/Desktop 驱动
- 支持六种固件框架的统一 WebSerial 刷写与远程工作台

## 适用场景

- 从设计文件一路产出 ESPHome 固件与可打样的 PCB 文件
- 通过 MCP 在 Claude Code 中以对话方式完成设计到刷机
- LoRaWAN 设备对接 ChirpStack 的组网与密钥配置
- 按手头元件库存核对 BOM 并生成采购清单

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: CPL / Gerber / drill), and a parametric OpenSCAD enclosure. Drive it
> L91: - MCP server — drive the studio from Claude Code / Desktop.
> L98: `v1.4.3` — on PyPI (`pip install wirestudio`). What 1.0 promises, and

## 星数曲线

```mermaid
xychart-beta
    title "moellere/WireStudio 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-29", "2026-12-15", "2026-12-19"]
    y-axis "stars" 27 --> 30
    line [29, 28, 29, 29]
```

2026-11-20 29 → 2026-12-19 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `1efddda80c4f` · [字段定义](../../DATASET.md)*
