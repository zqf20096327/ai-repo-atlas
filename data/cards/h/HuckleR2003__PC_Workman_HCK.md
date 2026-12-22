# HuckleR2003/PC_Workman_HCK

⭐ 77 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/HuckleR2003/PC_Workman_HCK) · [官网](https://pcworkman.dev) · 个人维护

**学习你电脑正常基线的 Windows 监控工具，离线解释为何变慢**

面向 Windows 桌面用户的系统监控与诊断程序：实时跟踪 CPU/GPU/RAM、温度、电压与进程，并按各负载场景学习本机的正常范围（Welford 累积器、SPC 控制限）来判定异常。内置离线助手 hck_GPT，以规则引擎为主、可选接入本地 Ollama 模型回答开放式问题，支持英文与波兰语自动检测，无需 API key 与云端 LLM。提供 Microsoft Store 版与免安装 ZIP，风扇驱动仅为可选实验功能且依赖外部硬件监控工具读取转速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按负载上下文学习本机温度/电压基线（Welford 在线累积器、Nelson 规则）
- 离线助手 hck_GPT：335 类问题、英/波双语、无需 API key
- 可选本地 Ollama 模型处理开放式问题
- 593 件离线硬件库的升级兼容性检查（适配 BIOS/插槽判断）

## 适用场景

- 直接用自然语言问"我的电脑为什么慢"并得到具体解释
- 判断陌生进程（如 cs2.exe）是否可疑
- 规划 CPU/GPU/内存升级前检查主板兼容性
- 按游戏与空闲场景分别了解本机正常温度范围

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L24: Most monitoring tools give you numbers. PC Workman gives you **answers**.
> L114: - **Hybrid Engine**: rule-based responses for known intents, an optional local Ollama model for open-ended questio
> L120: - SQLite user knowledge base (hardware profile, usage patterns) at `AppData/Local/`

## 星数曲线

```mermaid
xychart-beta
    title "HuckleR2003/PC_Workman_HCK 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-16", "2026-12-22"]
    y-axis "stars" 74 --> 78
    line [75, 76, 77, 77]
```

2026-11-23 75 → 2026-12-22 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `fb640da773a8` · [字段定义](../../DATASET.md)*
