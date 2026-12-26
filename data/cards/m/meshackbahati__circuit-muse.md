# meshackbahati/circuit-muse

⭐ 12 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/meshackbahati/circuit-muse) · 个人维护

**桌面单片机电路搭建与仿真工具，内置可操作电路的 AI 助手**

CircuitMuse 是一款桌面应用，用于搭建单片机电路：画布、代码编辑器、本地 Python 引擎编译，以及 avr8js/rp2040js/QEMU 多种板级仿真器。助手面板可通过工具检查和修改画布、编写固件、编译运行、读取串口、排除故障并烧录到实体板。支持 Arduino、ESP32、RP2040、STM32 等板型家族，多板电路、示波器、串口监视器、原理图与 KiCad 导出。Release 包捆绑桌面外壳、Python 引擎与 Arduino CLI，仿真与项目数据留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多板型家族仿真：avr8js/rp2040js/QEMU，覆盖 Arduino、ESP32、RP2040、STM32、树莓派
- 助手分阶段工作流（inspect/build/wire/verify/compile/run），工具层强制顺序并含完成门控
- 自动原理图生成并导出 KiCad 工程、原理图与网表
- 串口监视器、板级感知示波器、仿真期声音与交互式元件

## 适用场景

- 不开实体板就在桌面仿真 Arduino/ESP32 固件运行
- 让助手代为搭建电路、写代码、编译并排查接线问题
- 把画布电路导出为 KiCad 工程继续设计
- 通过 USB 烧录已编译固件到实体开发板

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: CircuitMuse is a desktop application for building microcontroller circuits. The workspace holds a canvas with electr
> L96: The assistant works in stages: inspect, build and wire, write code, verify electrically, compile, run, observe, deb

## 星数曲线

```mermaid
xychart-beta
    title "meshackbahati/circuit-muse 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-22", "2026-12-26"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-11-29 10 → 2026-12-26 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `95ba21c14030` · [字段定义](../../DATASET.md)*
