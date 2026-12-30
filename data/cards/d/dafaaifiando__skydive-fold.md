# dafaaifiando/skydive-fold

⭐ 16 · Kotlin · MIT · 推送 2026-12-23 · [GitHub](https://github.com/dafaaifiando/skydive-fold) · 个人维护

**面向 Galaxy Z Fold 7 的免 root 安卓自主 OS Agent**

以 Kotlin + Jetpack Compose 编写、针对 Samsung Galaxy Z Fold 7（Android 11–16 / One UI 8）的免 root 自主 AI OS Agent。采用双引擎架构：Gemini Live WebSocket 语音壳负责双向对话与单步指令，异步自主 GUI Agent 按 Observe→Plan→Act→Reflector 循环执行跨应用多步任务，可配置 Z.ai GLM-5.4/OpenAI/OpenRouter 执行。支持 5 色多光标批操作、双指捏合缩放、分屏滚动、Sherpa-ONNX 离线唤醒词、Shizuku 可选加速及银行类应用隐私排除。提供 Releases 预构建 APK 与源码构建（需 JDK 21 + Android SDK）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双引擎架构：Gemini Live 语音壳与异步自主 GUI Agent 解耦，支持语音中途指挥与打断取消
- Observe→Plan→Act→Reflector 自验证循环，含卡死自动恢复与 UI-TARS 可选回退
- 5 色多光标批量操作、双指捏合缩放与 Z Fold 7 分屏独立滚动
- Sherpa-ONNX 离线唤醒词、设备端 Privacy Shield 与 m-Banking Safe Mode

## 适用场景

- 在折叠屏手机上用语音指挥 AI 跨应用完成购物、消息、工作流任务
- 免 root 自动化操作 Instagram/TikTok/WebView 等界面元素
- 通过 Shizuku 加速截屏刷新并直接切换 Wi-Fi/蓝牙等系统开关
- 银行类场景下启用隐私排除与安全模式限制自动化范围

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: A **100% non-root**, Dual-Engine autonomous AI OS agent for Android (Kotlin + Jetpack Compose), engineered for the *
> L18:  - **Autonomous Frontier Agent (`delegate_autonomous_task`):** Multi-step, cross-app, creative, shopping, messaging

## 星数曲线

```mermaid
xychart-beta
    title "dafaaifiando/skydive-fold 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-27", "2026-12-30"]
    y-axis "stars" 4 --> 17
    line [5, 15, 16, 16]
```

2026-12-20 5 → 2026-12-30 16（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d8185229dd9a` · [字段定义](../../DATASET.md)*
