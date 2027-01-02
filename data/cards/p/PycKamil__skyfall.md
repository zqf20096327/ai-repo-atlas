# PycKamil/skyfall

⭐ 3,470 · Swift · MIT · 推送 2027-01-01 · [GitHub](https://github.com/PycKamil/skyfall) · [官网](https://skyfallmac.github.io/) · 个人维护

**macOS 本地运行的 computer-use 代理，屏幕理解与操作全程端侧**

驻留菜单栏的 macOS computer-use 代理：读取屏幕、规划并逐条执行动作，规划与视觉理解经 LiteRT-LM 在 Apple Neural Engine 上用微调版 Gemma 4 E2B 端侧推理，语音可选 Parakeet TDT/Silero VAD 或 Apple SpeechAnalyzer。执行前按应用逐个征求许可，不可逆操作始终确认，设全局停止快捷键与动作历史隐私开关。要求 Apple silicon、macOS 27+，安装时下载约 3.2 GB 模型；README 明确标注为 alpha，基于 LiteRT-LM nightly 构建。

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

- 规划与屏幕理解在 Apple Neural Engine 端侧运行，拒绝托管推理端点
- 决策级联：即时规则层→模型路由→元素选择→截图查看
- 按应用的动作许可（Allow Once/Always/Just Show Me）与不可逆操作确认
- 可选端侧语音输入，支持 "Hey Skyfall" 唤醒与按键说话

## 适用场景

- 用语音或文字让 Mac 代为完成窗口、标签页、菜单等操作
- 不想把屏幕截图与提示词发到云端的本地自动化
- 预览模式下先看代理计划的动作再允许执行

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local-first computer-use agent for macOS.
> L41: run on the Apple Neural Engine through LiteRT-LM and Gemma 4 E2B; vision
> L54: - Never call a hosted model API or accept a non-loopback inference endpoint.

## 星数曲线

```mermaid
xychart-beta
    title "PycKamil/skyfall 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3106 --> 3469
    line [3136, 3323, 3400, 3439, 3439]
```

2026-12-28 3,136 → 2027-01-02 3,439（+303）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `8472d5a5b7d7` · [字段定义](../../DATASET.md)*
