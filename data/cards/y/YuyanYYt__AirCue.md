# YuyanYYt/AirCue

⭐ 66 · Swift · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/YuyanYYt/AirCue) · 个人维护 · 中文 README

**macOS 菜单栏实时语音视觉桌面助手：看屏替你操作**

常驻菜单栏的 macOS 原生多模态桌面助手，基于 Swift 5/AppKit 与 Rust 内核构建。通过实时语音与屏幕截图理解界面，自主规划并执行点击、输入、滚动、多步任务编排或「只标不点」的屏幕标注，支持语音打断、全局 Esc 急停与人工接管。提供 WebRTC Live、Realtime WebSocket、流式 ASR 三种通道组合，可接入任意 OpenAI 兼容视觉模型；本地 Rust 内核校验动作 Schema 并拦截高危操作，配置与数据本地保存。需 macOS 14+ Apple Silicon，提供 dmg/zip 安装包与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebRTC Live / Realtime WebSocket / 流式 ASR 三种语音-视觉组合模式
- Rust 安全内核 <1ms 完成动作校验并拦截密码、支付、删除类风险动作
- 开口瞬间时间轴关键帧回溯与共享 KV 按需反思（快慢双脑）
- 透明标注层「只标不点」屏幕引导与浮动便签

## 适用场景

- 用语音指挥助手在 Mac 上完成点击、输入、搜索等多步操作
- 任务执行中随时语音打断或 Esc 急停接管
- 向他人演示操作步骤时用屏幕标注而不实际点击
- 配置多套视觉模型方案并一键切换

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: **AirCue** 是一款轻量级、常驻菜单栏的 macOS 原生多模态桌面助手，基于 **Swift 5 / AppKit** 与 **Rust 安全内核**构建。它通过实时语音与屏幕视觉理解当前工作界面，自主规划并执行点击、输
> L159: |**ASR + 视觉模型**|系统听写 / HTTP / WebSocket 流式识别|任意 OpenAI 兼容 Chat / Responses / WebSocket 视觉模型|**自由度最高**，可接入任意大模型 API
> L185: |**本地安全内核**|Rust (`Core/src/lib.rs`, `libcptdive_core`)|`< 1 ms` 动作 Schema 校验、绘图 DSL 解析与两层不可逆风险门控|

## 星数曲线

```mermaid
xychart-beta
    title "YuyanYYt/AirCue 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 24 --> 69
    line [27, 33, 34, 53, 55, 66]
```

2026-12-25 27 → 2027-01-01 66（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6dc78351b2bb` · [字段定义](../../DATASET.md)*
