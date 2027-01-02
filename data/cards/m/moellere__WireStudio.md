# moellere/WireStudio

⭐ 30 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/moellere/WireStudio) · [官网](https://wirestudio.io) · 个人维护

**给嵌入式开发者的 ESP32/ESP8266 硬件设计工具，从单一设计文件生成固件与 PCB**

以一份 `design.json`（板卡+元件+连接）驱动全部产物：CSP 求解器分配合法引脚，校验器检出 boot-strap/ADC2-WiFi/电压冲突，随后生成 ESPHome YAML、Tasmota 模板、WLED、LoRaWAN、Meshtastic、CircuitPython/MicroPython 固件、ASCII 接线图、KiCad 原理图与 PCB、JLCPCB 制造包及 OpenSCAD 外壳。可通过 Web UI、内置 agent 或任意 MCP 客户端操作。组件库存支持与 BOM 交叉核对并推荐替代料。经 PyPI 安装，文档说明可用 Docker/Kubernetes 自托管。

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

- 单一 design.json 同时生成固件、接线图、原理图、PCB、制造包与外壳
- CSP 引脚求解器与电气校验（boot-strap/ADC2-WiFi/电压冲突）
- 一次烧录对话框覆盖六种固件框架（WebSerial + esptool-js）
- MCP server 可让 headless 客户端从 design.json 走到已入网设备

## 适用场景

- 为 ESP32/ESP8266 设备完成从选型到打板的完整设计流程
- 生成并通过 CI 门禁验证的 ESPHome YAML 固件
- 管理 LoRaWAN 无线板的固件烧录与 ChirpStack 入网配置
- 用手头元件库存核对 BOM 并生成采购清单

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: CPL / Gerber / drill), and a parametric OpenSCAD enclosure. Drive it
> L12: from the web UI, the built-in agent, or any MCP client.
> L91: - MCP server — drive the studio from Claude Code / Desktop.

## 星数曲线

```mermaid
xychart-beta
    title "moellere/WireStudio 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-31", "2027-01-02"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-12-03 28 → 2027-01-02 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 low · 依据 README sha `d373d682e350` · [字段定义](../../DATASET.md)*
