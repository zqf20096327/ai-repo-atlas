# PycKamil/skyfall

⭐ 3,323 · Swift · MIT · 推送 2026-12-29 · [GitHub](https://github.com/PycKamil/skyfall) · [官网](https://skyfallmac.github.io/) · 个人维护

**macOS 本地运行的 computer-use agent：读屏规划操作不上云**

运行在菜单栏的 macOS 智能体应用：读取屏幕后通过即时规则层、模型路由和视觉定位生成下一步动作，经用户确认后才在允许的应用中执行点击与输入。推理基于 Gemma 4 E2B 微调模型，经 LiteRT-LM 在 Apple Neural Engine 上本地运行，语音输入用 Parakeet TDT 与 Silero VAD。设计目标明确拒绝任何托管模型 API。状态为 alpha，依赖 macOS 27 以上与 nightly 构建运行时，模型下载约 3.2 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 屏幕理解与规划在 Apple Neural Engine 本地推理，拒绝托管 API
- 执行前确认机制：按应用授权，不可逆操作必须确认，带全局停止快捷键
- 决策级联：即时规则层→模型路由（8 类动作，阈值 0.8）→模型选元素→截图查看
- 可选离线语音输入（Parakeet TDT + Silero VAD）与 Apple SpeechAnalyzer

## 适用场景

- 用语音或文字让 Mac 代为执行点击、输入、打开应用等操作
- 在不把屏幕内容发送到云端的前提下自动化桌面任务
- 对邮件等应用中的重复操作进行分步执行与确认

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local-first computer-use agent for macOS.
> L40: run on the Apple Neural Engine through LiteRT-LM and Gemma 4 E2B; vision
> L51:  reject hosted inference.

## 星数曲线

```mermaid
xychart-beta
    title "PycKamil/skyfall 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 3118 --> 3341
    line [3136, 3323]
```

2026-12-28 3,136 → 2026-12-30 3,323（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `0187278daf69` · [字段定义](../../DATASET.md)*
