# Keven-Crick/hardwire

⭐ 247 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Keven-Crick/hardwire) · [官网](https://kevencrick.com/p/hardwire/) · 个人维护

**本地 AI agent 电子制作工作台：从自有元件规划接线、写固件并烧录**

运行在本机的电子制作工作台：用户把订单、收据、表格、照片等丢入对话，agent 将元件整理进 Hardware Explorer 库存；随后按一句话需求由外部 agent 选择元件、规划 3D 接线、编写并烧录固件，可在页面内虚拟板或真实板上测试，并生成打印指南、KiCad 原理图、缺件购物清单与可 3D 打印外壳。支持 Arduino/RP2040/ESP32/STM32 等真实板与虚拟板。当前为 alpha 阶段，状态表说明已验证的范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 PDF/Excel/照片等文件自动建立元件库存（Hardware Explorer）
- 虚拟 Arduino、Pico、ESP32 板在页面内运行同一固件镜像，含 Wi-Fi 模拟
- 3D 视图显示导线电压/LED 电流并告警，逻辑分析仪读取 I2C/SPI/串口/PWM
- 生成打印构建指南、KiCad 原理图、购物清单与自动贴合的外壳

## 适用场景

- 用家里已有的元件做一个小装置，如土壤湿度提醒器
- 没有实体开发板时在虚拟板上完成原型
- 整理抽屉里的电子元件并生成缺件清单
- 为一板一壳的设计生成可打印外壳

## 场景标签

`编码 Agent` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L3: **Say what you want to build. The AI agent you already use picks the parts, wires them in 3D, writes the firmware, f
> L131: |A program you already use|Codex, Claude, Antigravity or Grok Build, with its own sign-in|
> L168: Hardwire runs locally and connects to whatever CLI tools, API keys, or local models you configure on your own mach

## 星数曲线

```mermaid
xychart-beta
    title "Keven-Crick/hardwire 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 269
    line [19, 247]
```

2026-12-30 19 → 2026-12-31 247（+228）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `f2a1afd4415f` · [字段定义](../../DATASET.md)*
