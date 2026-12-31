# PycKamil/skyfall

⭐ 3,400 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/PycKamil/skyfall) · [官网](https://skyfallmac.github.io/) · 个人维护

**macOS 本地运行的 computer-use agent：读屏规划操作**

面向 macOS（Apple silicon）的本地优先 computer-use agent：常驻菜单栏，用户语音或文字下达请求，应用读取屏幕后通过决策级联（规则层→路由→模型选元素→截图视觉定位）给出下一步操作，行动前需用户确认。规划与屏幕理解经 LiteRT-LM 在 Apple Neural Engine 上运行 Gemma 4 E2B 微调模型；语音输入可选 Parakeet TDT + Silero VAD 或 Apple SpeechAnalyzer。下载约 3.2 GB 模型后推理全程本地，拒绝托管 API。当前为 alpha，依赖 LiteRT-LM nightly 构建。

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

- 屏幕理解与规划经 LiteRT-LM 在 Apple Neural Engine 本地运行，拒绝托管推理端点
- 决策级联：即时规则层、模型路由、元素选择与截图视觉定位
- 行动前确认机制：按应用授权（Allow Once/Always/Just Show Me），不可逆操作必须确认
- 可选本地语音输入（Parakeet TDT 0.6B v3 int8 + Silero VAD）

## 适用场景

- 用语音或文字让 Mac 自动完成窗口、标签页、菜单等操作
- 不希望屏幕内容离开本机的桌面自动化
- 需要每一步操作先预览确认的可控 agent 工作流

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local-first computer-use agent for macOS.
> L41: run on the Apple Neural Engine through LiteRT-LM and Gemma 4 E2B; vision
> L51: - Run planning and screen understanding through models installed on this Mac;

## 星数曲线

```mermaid
xychart-beta
    title "PycKamil/skyfall 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3110 --> 3426
    line [3136, 3323, 3400]
```

2026-12-28 3,136 → 2026-12-31 3,400（+264）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `20f387f69263` · [字段定义](../../DATASET.md)*
