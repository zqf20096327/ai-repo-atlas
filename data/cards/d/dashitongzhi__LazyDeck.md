# dashitongzhi/LazyDeck

⭐ 4 · Dart · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/dashitongzhi/LazyDeck) · 个人维护 · 中文 README

**零中转手机遥控 Mac 触控板与快捷键控制台**

基于 Flutter（iOS 端）与 Rust 守护进程 + SwiftUI（macOS 端）的配套应用，将 iPhone 变为带 4×3 自定义快捷键区的 Force Touch 触控板。连接通道按 USB → AWDL → LAN → BLE 优先级自动切换，无需公网中转，HMAC 挑战应答鉴权。支持完整 macOS 多指手势、拖拽锁定、静音滚动、双模式语音输入（Mac/Iphone 麦克风），快捷键布局经 config.yaml 热同步，可由 AI Coding Agent 按 AGENTS.md 自动编辑配置。macOS 需 13.0+，iOS 端需签名侧载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- USB/AWDL/LAN/BLE 四通道无感优先级切换，零公网中转
- 完整 macOS 多指手势表与 0.52 秒长按拖拽锁定
- config.yaml 快捷键配置 250ms 热同步，支持 AGENTS.md 供 AI Agent 自动修改
- 双模式语音输入：Mac 麦克风自动枚举设备与 iPhone SFSpeechRecognizer 流式识别

## 适用场景

- 躺姿远距离用 iPhone 遥控 MacBook 触控板与打字
- 给 ADE/AI Coding 工具自定义快捷键控制台
- 演示或开发联调中切换应用、开终端、调试面板

## 场景标签

 · 领域:桌面工具/远程控制

## 证据(README 行号)

> L6:  零公网中转、超低延迟的手机遥控 MacBook 控制台 — 将你的 iPhone 变成一块自带 4×3 自定义快捷键区的 Force Touch 触控板
> L117: 如果你使用 AI Coding Agent 或各类 ADE 工具，直接让它阅读仓库根目录的 AGENTS.md 即可自动帮你增删改快捷键配置。完整协议与架构详见 docs/DESIGN.md。
> L55: - **无感优先级切换（`USB → AWDL 近场无线 → LAN → BLE 备用`）**：新通道通过 HMAC 挑战应答鉴权后平滑接管，不会在握手失败时打断当前连接；手机端切换任意连接模式即点即生效，iPhone 锁屏唤醒后

## 星数曲线

```mermaid
xychart-beta
    title "dashitongzhi/LazyDeck 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e3d45145d130` · [字段定义](../../DATASET.md)*
