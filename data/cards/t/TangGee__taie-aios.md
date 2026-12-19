# TangGee/taie-aios

⭐ 3 · Java · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/TangGee/taie-aios) · 个人维护 · 中文 README

**面向 Pixel 8 Pro 的定制 AOSP 15 AI 原生移动操作系统**

基于 AOSP 15 的定制 ROM，将 AI agent 集成到操作系统层：通过补丁版 InputDispatcher 在 OS 层直接注入 InputEvent，配合专用虚拟工作区显示器实现后台并发应用自动化；内置 Debian Bookworm ARM64 rootfs（SELinux Enforcing）运行 Codex/Kimi/DeepSeek 等多个本地 agent；使用 Pixel 8 Pro 的 AoC DSP 硬件低功耗唤醒词路径；提供浮窗预览与一键人工接管。从源码构建需 Linux x86_64 主机、32GB+ 内存与约 350GB 磁盘空间，目前仅在 Pixel 8 Pro 上验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 补丁版 InputDispatcher 在 OS 层直接注入 InputEvent，不经 Accessibility 钩子
- 专用虚拟工作区显示器支持后台并发应用自动化，含浮窗预览与一键接管
- 内置 Debian 12 ARM64 运行时，本地运行 Codex/Kimi Code/DeepSeek 等多 agent
- 利用 Pixel AoC DSP 硬件 SoundTrigger 管线实现低功耗唤醒词，支持 logit 阈值调优

## 适用场景

- 在手机后台用 agent 驱动应用完成自动化任务而不占用主屏
- 在设备本地运行编码 agent 编写、签名、安装并 UI 测试 APK
- 为 AOSP 15 设备移植 OS 层输入注入与多 agent 运行时框架

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Tai'e AIOS** (named after the ancient Chinese sword *Tai'e* / 太阿) is a custom **AOSP 15** AI-native mobile operati
> L7: Instead of relying on fragile Accessibility overlays or Shizuku workarounds that hijack your foreground screen, Tai'
> L59:  - Runs **Codex**, **Kimi Code**, **DSH (DeepSeek)**, **ARTEMIS**, and **OpenGCUA** locally inside a Debian Bookwor

## 星数曲线

```mermaid
xychart-beta
    title "TangGee/taie-aios 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `0f1753c8f4ba` · [字段定义](../../DATASET.md)*
