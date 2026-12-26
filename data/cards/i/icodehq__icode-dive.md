# icodehq/icode-dive

⭐ 609 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护 · 中文 README

**语音优先的桌面 computer-use 编排器，向编码代理递交确认后的提示**

Electron 外壳加 Go sidecar 的桌面工具：按住快捷键说话，STT 转写语音，回合制规划模型观察活动窗口并驱动工具循环，每个动作按本地策略校验（dry-run/review/auto），TTS 播报结果，全程写入本地 JSONL 审计日志并可回放；也可将语音内容连同截取的活动窗口画面整理为提示，经语音确认后以结构化无头会话递交给 12 个编码代理。安装方式为下载 Windows/macOS/Linux 安装包或源码构建，无遥测、无监听端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音输入→回合制规划→动作校验→TTS 播报的完整 computer-use 循环
- 活动窗口截图与目标锚定 Confirm Pill 的动作审批机制
- 本地 JSONL 审计日志与仅渲染层的回放
- 单一语音入口向 12 个编码代理递交提示与画面

## 适用场景

- 用语音指挥桌面操作并逐动作审批
- 对屏幕上的报错说 fix this 并递交给编码代理修复
- 需要本地审计记录的桌面自动化

## 场景标签

`GUI 自动化` `编码 Agent` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L8:  iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that transcribes you
> L99: **Say it. Dive does it.** iCode Dive is an open-source, voice-first computer-use harness: a floating Orb, a transie
> L42: 2. **Connect a provider.** On first launch, Onboarding asks you to choose a voice mode and connect its model. **Age

## 星数曲线

```mermaid
xychart-beta
    title "icodehq/icode-dive 星数(近 10 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 411 --> 627
    line [429, 536, 561, 565, 570, 577, 602, 603, 608, 609]
```

2026-12-17 429 → 2026-12-26 609（+180）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1fbdb2401196` · [字段定义](../../DATASET.md)*
