# gustavorubim/proatc

⭐ 4 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/gustavorubim/proatc) · [官网](https://github.com/gustavorubim/proatc/releases/latest) · 个人维护

**面向 X-Plane 12 飞行员的语音 AI 空管模拟应用**

开源桌面应用（Electron + Python），在 X-Plane 12 中扮演从放行到落地的各管制席位，支持 IFR/VFR 与任意机场。语音识别与发声在本机运行，语义理解经用户自己的 OpenRouter key（约每航段一美分）或本地模型完成；管制逻辑使用模拟器真实频率、滑行道、SID/STAR 与空域数据，集成 SimBrief 与 Navigraph，并提供真实世界航班显示、CPDLC 数据链（试用）、航后讲评。Windows 为主要开发平台，macOS/Linux 版本经自动化测试构建但尚未经实飞验证，仅支持英语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地语音识别与发声，语义理解可用 OpenRouter key 或免费本地模型
- 管制使用模拟器真实频率、滑行道、SID/STAR 与空域，基于 48,400 条真实进近数据校准减速节奏
- 真实世界航班显示（adsb.lol 数据），管制能看到并配合真实飞机调配你
- Speak/click/type 三种指令方式，带短语转换与副驾驶代答

## 适用场景

- 在 X-Plane 12 里用麦克风与真实流程的管制对话飞完整 IFR/VFR 航段
- 用 SimBrief 计划飞行并验证导航数据周期一致
- 航后复盘：查看哪些通话遗漏或时机错误
- 开启真实航班流量，感受按真实到场排队进场

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Talk to air traffic control in X-Plane 12 with your own voice. Pro ATC is a free, open-source app that plays every c
> L30: - **Free.** Voices and speech recognition run on your computer. Understanding what you said uses your own OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "gustavorubim/proatc 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-19", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `639527f8ddd8` · [字段定义](../../DATASET.md)*
