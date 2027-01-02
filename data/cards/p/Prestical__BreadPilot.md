# Prestical/BreadPilot

⭐ 79 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Prestical/BreadPilot) · 个人维护

**3D 面包板电子实验室：描述想法，分步学会搭电路**

面向 Raspberry Pi Pico 2 W 与 Arduino Uno R3 的桌面 3D 电子实验室，含三种模式：Build（输入想法后生成经校验的电路、编号接线步骤与代码）、Learn（Pico 11 课、Uno 9 课，含纠错页）、Playground（Beta，手动摆件布线并运行代码）。代码经接线交叉校验并在模拟电路上运行测试后再烧录。运行于 macOS/Windows/Linux，AI 通过 Ollama 本地模型实现，OpenAI 为可选项；课程与 Playground 无需 AI，项目数据本地加密存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Build 模式：想法 → 计划 → 布线 → 代码，接线经短路/缺电阻/GPIO 5V 等校验
- 代码在模拟电路（MicroPython 1.29 / ATmega328P 模拟）上运行测试后生成 .uf2 或经 USB 上传
- Ollama 本地模型运行，含按内存大小的本地模型选择器；OpenAI 可选
- 20 个基础/传感器元件与 I2C 模块清单，支持 3D 交互运行

## 适用场景

- 零基础学习在面包板上搭 Pico/Arduino 电路
- 描述一个硬件项目想法，按分步指引搭建并烧录
- 离线在 Playground 手动练习布线与写代码

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L20: BreadPilot is a 3D electronics lab for the **Raspberry Pi Pico 2 W** and the **Arduino Uno R3**.
> L26: own computer with a local AI model; the lessons and the Playground need no AI at all.
> L51: |**Local first**|A desktop app for macOS, Windows and Linux, with a local AI model through Ollama. Your projects ar

## 星数曲线

```mermaid
xychart-beta
    title "Prestical/BreadPilot 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 84
    line [12, 14, 17, 18, 19, 20, 21, 23, 25, 26, 27, 53, 61, 68, 73, 74, 77, 78, 78]
```

2026-12-03 12 → 2027-01-02 78（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `adcc0a552bd5` · [字段定义](../../DATASET.md)*
