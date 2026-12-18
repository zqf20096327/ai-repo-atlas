# tapilot-ai/tapilot

⭐ 146 · HTML · MIT · 推送 2026-12-09 · [GitHub](https://github.com/tapilot-ai/tapilot) · [官网](https://tapilot.lifeos.md) · 组织维护 · 中文 README

**用自然语言操控 Android 手机屏幕的 AI agent 应用**

Tapilot 是一个 Android 应用，用户以自然语言下达任务，由 Midscene 提供视觉规划、定位、动作执行与 HTML 回放报告，应用自身提供原生 UI、设备适配层、模型传输、会话保存与任务生命周期管理。通过 Android Accessibility 执行操作，日常使用无需 ADB、Shizuku 或 root；模型推理走用户配置的远程 HTTP(S) API，本地编排不等于离线推理。要求 arm64 Android 11+ 手机与受支持的视觉模型，项目处于实验阶段，Beta APK 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言跨应用任务执行，可中途追加指令、停止与接管
- 每步操作附带独立截图校验，生成 Midscene HTML 回放报告
- 内置 Node.js worker 在手机上运行编排
- 可选 Volcengine/Deepgram 语音输入与朗读

## 适用场景

- 让 AI 代为在手机上点按、滑动、输入并完成跨应用任务
- 执行后回看截图与操作记录核验结果
- 通过 Wi-Fi 从电脑配对控制手机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Give your Android phone a task in plain language.**
> L118: Midscene supplies the visual planning, locating, action execution and reports.
> L121: model inference uses the configured remote provider. **On-device orchestration

## 星数曲线

```mermaid
xychart-beta
    title "tapilot-ai/tapilot 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-18"]
    y-axis "stars" 137 --> 147
    line [138, 139, 140, 142, 144, 145, 146, 146]
```

2026-11-19 138 → 2026-12-18 146（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b7eb7aacc04d` · [字段定义](../../DATASET.md)*
