# franciscoaldun/silicio

⭐ 16 · 推送 2026-12-25 · [GitHub](https://github.com/franciscoaldun/silicio) · [官网](https://silicio.app) · 个人维护

**用自然语言与你共同设计芯片和电路板的 Windows 模拟器**

面向电子学习者与教学者的 Windows 电路设计模拟程序：输入想法后由 AI（接入 Claude/ChatGPT/Gemini 等，用用户自己的账号）共同设计芯片与板卡，逐层绘制硅片并 3D 运行，可下钻到晶体管级。兼作常规面包板仿真（41 种真实元件行为）、ESP32-C3/Arduino Uno 编译运行、虚拟仪器（示波器/逻辑分析仪等）、PCB 编辑器并可导出 KiCad 与 JLCPCB 制造文件。免费版功能齐全但不能保存/导出；Premium 为付费解锁（一次付费或 Microsoft Store）。非开源，专有许可，Windows 10/11 64 位，可离线运行（AI 功能除外）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言输入，AI 配合设计芯片并逐层绘制硅片，可缩放到晶体管级
- 面包板仿真：74HC 芯片、555、运放等 41 种元件，含真实失效行为
- ESP32-C3 与 Arduino Uno 写 C 代码按 F9 在模拟芯片内编译运行，带串口监视器
- PCB 编辑器支持双面板、盲埋孔、3D 视图，输出 JLCPCB 下单文件

## 适用场景

- 自学或课堂教学中搭建并观察数字电路从板级到晶体管的运行
- 在买元件前用真实失效规则验证面包板电路
- 设计 PCB 并导出 KiCad 工程与制造文件打样
- 用 Verilog 观察代码如何变为门与晶体管

## 场景标签

 · 领域:电子设计自动化/教育

## 证据(README 行号)

> L5: hi, i'm francisco, from chile. silicio is a windows program where you say what you want to invent and it designs the
> L17: you type an idea in your own words. silicio asks what's missing, with buttons, designs the chip, draws the silicon 
> L61: download Silicio-2.0.0-instalar.exe (77 mb), or the portable zip if you don't want to install anything. the free ve

## 星数曲线

```mermaid
xychart-beta
    title "franciscoaldun/silicio 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-26 16 → 2026-12-27 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `020771ba0ee1` · [字段定义](../../DATASET.md)*
