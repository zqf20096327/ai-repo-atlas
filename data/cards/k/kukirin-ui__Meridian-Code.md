# kukirin-ui/Meridian-Code

⭐ 3 · JavaScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/kukirin-ui/Meridian-Code) · [官网](https://kukirin-ui.github.io/meridian-site/) · 个人维护

**无 root 安卓端工程工作台：五套 APK 集成本地 LLM、调试与媒体引擎**

五个模块化 Android 应用（Core/Parallel/Chat/Gaming/NullCloud），把手机变成无需 root、无需 PC 的工程工作台：通过 AVF 在设备上运行 Alpine Linux 虚拟机、在 Termux 内构建安卓应用、提供 12 种语言的错误解析与 SBFL 故障定位，修复需在 Termux 沙箱验证通过后才保留。另有确定性场景渲染与图表引擎、硬件遥测与游戏配置。AI 部分为可选项：Chat 通过 llama.cpp 运行本地 GGUF 模型及 LiteRT-LM，本版本关闭在线服务商。需 Android 11+，安装 meridian-core.apk 后按需加装其余 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AVF 无 root 运行 Alpine Linux aarch64 虚拟机并保留后台控制台
- Fixer：SBFL 故障定位 + ddmin 增量调试 + Termux 沙箱验证修复
- 确定性媒体引擎：位一致 PNG/SVG/WAV 渲染与 10 类技术图表生成
- 本地 GGUF（llama.cpp）与 LiteRT-LM 模型，可选 LAN 手机间模型网格

## 适用场景

- 在手机上直接构建与调试安卓应用和 ROM
- 无需云端在本地运行语言模型进行对话与代码修复
- 用沙箱验证的自动化流程定位并修复多语言代码错误
- 采集 CPU/GPU/温度遥测并按游戏配置性能档案

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **What it is.** Five free Android apps that turn a phone into a workbench: talk to language models that run on the 
> L91: - **Meridian Chat, Aurora & Hardened Command Deck (Optional Local AI and Voice)**: Supports local GGUF models throu

## 星数曲线

```mermaid
xychart-beta
    title "kukirin-ui/Meridian-Code 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `57d48d3b255d` · [字段定义](../../DATASET.md)*
