# Keven-Crick/hardwire

⭐ 284 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Keven-Crick/hardwire) · [官网](https://kevencrick.com/p/hardwire/) · 个人维护 · 中文 README

**面向嵌入式开发者的本地 AI agent 硬件工作台**

本地运行的 AI agent 硬件工作台：读取用户已有的元件清单（PDF/Excel/照片等）建立元件库，由外部 agent 规划 3D 接线、编写固件、刷写到真实或虚拟开发板（ESP32/Arduino/Pico/STM32），页面内虚拟板可模拟显示屏、传感器并测量电压电流，最后生成打印外壳与 KiCad 原理图。需自备外部 agent（Codex/Claude 等）或 API key，或本地 Ollama/LM Studio 模型；当前为 alpha 阶段。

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

- 读取订单/收据/表格/照片自动建立元件库
- 虚拟板运行与真实板相同固件镜像，支持页内 Wi-Fi 模拟
- 3D 视图测量导线电压、LED 电流并给出过载警告
- 支持 Codex/Claude/Antigravity/Grok Build 及 OpenAI 兼容 API

## 适用场景

- 用手头元件从一句话生成可运行的嵌入式小项目
- 无实体板卡时在浏览器中虚拟测试固件
- 为自制电路自动生成打印外壳与购物清单

## 场景标签

`编码 Agent` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L5: **Say what you want to build. The AI agent you already use picks the parts, wires them in 3D, writes the firmware, f
> L129: **An agent.** One of these:
> L133: |A program you already use|Codex, Claude, Antigravity or Grok Build, with its own sign-in|

## 星数曲线

```mermaid
xychart-beta
    title "Keven-Crick/hardwire 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 310
    line [19, 247, 284]
```

2026-12-30 19 → 2027-01-01 284（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `07db6d5ff972` · [字段定义](../../DATASET.md)*
