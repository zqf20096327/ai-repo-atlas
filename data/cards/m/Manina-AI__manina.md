# Manina-AI/manina

⭐ 309 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Manina-AI/manina) · [官网](https://manina.ai/cli) · 组织维护 · 中文 README

**用自研手机操作模型控制真实 iPhone/Android 执行任务**

Manina 提供 CLI 与托管 API，以自研 phone-use 模型（Manina-4B-Lite/HD）驱动真实手机：屏幕经 H.264 视频流（Android/scrcpy）或 AirPlay 镜像（iPhone）读取，触控以 UHID 模拟手指输入。定位接口接收截图与自然语言目标，返回点击坐标，100~300ms 响应、按调用计费。支持多台手机、iOS 模拟器、文件推送，并可通过 skill 或 MCP 服务器接入 Claude Code、Codex 等编程 agent。iPhone 配对需 Mac 或带蓝牙的 Windows PC。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 4B phone-use 模型，ScreenSpot-v2 mobile 96.81%
- 屏幕以视频流读取（约 40ms/帧），UHID 触控模拟手指
- 提供 Locate API、MCP 服务器与 Claude Code/Codex 技能安装
- 支持多手机、iOS 模拟器与 Wi-Fi 无线调试配对

## 适用场景

- 让 AI 代我在手机上比价并完成下单操作
- 为编程 agent 接入真实手机操作能力
- 批量自动化测试多台真机上的应用流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Control one real phone or many with Manina's own phone-use model — sign in and use it yourself, or hand it to coding
> L54: |**Model**|**Manina's own phone model**, trained to locate and act on phone screens|A general-purpose vision model|
> L63: |**Manina&#8209;4B&#8209;Lite&#8209;1.0**|The model your tasks run on: Locate & Act for live phone steps, served by

## 星数曲线

```mermaid
xychart-beta
    title "Manina-AI/manina 星数(近 16 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 339
    line [3, 37, 62, 66, 69, 79, 81, 269, 281, 286, 287, 292, 296, 301, 306, 309]
```

2026-12-09 3 → 2026-12-26 309（+306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d54a2a3f6f53` · [字段定义](../../DATASET.md)*
