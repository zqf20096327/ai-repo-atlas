# VioletJane/Qgenie

⭐ 6 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/VioletJane/Qgenie) · 组织维护 · 中文 README

**用键鼠+AI Agent 操控和管理 Android 设备的工作台**

Qgenie 是面向 Windows 桌面与 Linux WebUI 的 Android 设备管理与 Agent 工作台：通过 scrcpy 投屏在电脑上完成滑动、打字、截图、传文件，支持 AVD、ReDroid、USB 真机与远程 ADB 四类设备接入。Agent 可根据自然语言需求修改 Kotlin 工程、构建 APK、在设备上自测并生成报告，还能诊断 Logcat 日志；工具通过 Skill 与 MCP（stdio/HTTP）接入，插件用 JavaScript SDK 编写。仅投屏使用时无需配置模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 scrcpy 的投屏操作：滑动、打字、共享剪贴板、截图、传文件
- Agent 修改 Kotlin 工程、构建 APK 并在设备上逐步自测、生成报告
- 支持 AVD、ReDroid、USB 真机、远程 ADB 四种设备接入方式
- MCP 双向接入（stdio/HTTP）与 JavaScript 插件 SDK

## 适用场景

- 在电脑上用键鼠操控 Android 手机或模拟器
- 从一句需求让 Agent 开发并交付 Android 应用 APK
- 让 Agent 自动执行测试用例并回看证据报告
- 交给 Agent 筛查和诊断 Logcat 报错

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3:  一体式 Android Agent 用键鼠操控手机，交给 Agent 执行任务，或从一句需求开始，开发、测试和调试 Android 应用。
> L15: 只想投屏？连接真机就能使用，无需配置模型或下载模拟器镜像。首次使用请选择上面的完整安装包，感知助手已随包提供。
> L59: - **选你熟悉的模型** · 配置内置供应商或自定义 API。执行任务时，Agent 可以结合屏幕和控件树定位目标。

## 星数曲线

```mermaid
xychart-beta
    title "VioletJane/Qgenie 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-26 4 → 2026-12-31 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `20370ec5ed2e` · [字段定义](../../DATASET.md)*
