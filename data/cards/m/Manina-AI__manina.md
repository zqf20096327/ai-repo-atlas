# Manina-AI/manina

⭐ 327 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Manina-AI/manina) · [官网](https://manina.ai/cli) · 组织维护 · 中文 README

**用自研手机操作模型控制真实 iPhone/Android 的 CLI 工具**

Manina 提供 CLI（manina）与托管 Locate API：发送手机截图与一句自然语言目标，模型返回点击坐标（100~300 ms）。Android 通过 adb/H.264 视频流与 UHID 触控接入，iPhone 通过蓝牙配对加 AirPlay 镜像接入，也可接 iOS Simulator。模型为自研 Manina-4B 系列，其中 4B-HD 为开放权重的 4B grounding 模型（ScreenSpot-v2 mobile 96.81%）。任务按调用计费到 Manina 账户；支持 Claude Code/Codex 技能安装与 MCP 服务器，供编码 agent 调用。实验性 Skydive 功能依赖 ChatGPT 账户权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自研 phone-use 模型 Manina-4B-Lite/HD，托管 API 返回点击坐标
- iPhone 走 AirPlay 镜像+蓝牙配对，Android 走视频流与 UHID 触控
- manina skill install 接入 Claude Code/Codex，另提供 MCP 服务器
- 开放权重模型 Manina-4B-HD 与 arXiv 论文、ScreenSpot-v2 成绩

## 适用场景

- 让 AI agent 在真实手机上执行操作任务
- 对多个 iPhone/Android 批量做自动化操作
- 在自动化测试中定位屏幕元素坐标

## 场景标签

`GUI 自动化` `编码 Agent` `目标检测` · 领域:效率与自动化

## 证据(README 行号)

> L7: Control one real phone or many with Manina's own phone-use model — sign in and use it yourself, or hand it to coding
> L63: |**Manina&#8209;4B&#8209;Lite&#8209;1.0**|The model your tasks run on: Locate & Act for live phone steps, served by
> L220: manina skill install      # for Claude Code and Codex; `manina skill install claude` for one

## 星数曲线

```mermaid
xychart-beta
    title "Manina-AI/manina 星数(近 20 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 359
    line [3, 37, 62, 66, 69, 79, 81, 269, 281, 286, 287, 292, 296, 301, 306, 309, 310, 313, 321, 327]
```

2026-12-09 3 → 2026-12-31 327（+324）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `16b997c73e8e` · [字段定义](../../DATASET.md)*
