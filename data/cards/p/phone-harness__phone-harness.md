# phone-harness/phone-harness

⭐ 7,708 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/phone-harness/phone-harness) · [官网](phone-harness.com) · 组织维护

**让 AI 编码 agent 操控真实手机（滑动/点按/输入/读屏）的工具**

phone-harness 是一个 CLI 与 MCP 服务，使 Claude Code、Codex 等 agent 能操控真实手机：提供 open_app、tap_text、type_text、screen 等预导入 helper。支持三种接入路径——iPhone 经 macOS iPhone Mirroring 窗口（Apple Vision OCR 读屏）、Android 经 adb（USB 或 Wi-Fi）、以及托管的 Phone Harness Cloud（Android 走 adb、iPhone 走 HTTPS）。设置流程由 agent 通过 setup prompt 自行安装并引导；`doctor` 命令检查环境。限制包括：无多点触控/摄像头/Face ID 流程、OCR 只识别文字、锁屏需用户介入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一套 helper 驱动 iPhone/Android/云端手机，脚本可跨设备复用
- iPhone 通过 iPhone Mirroring + Vision OCR，无需越狱、手机上不装任何东西
- 提供 MCP 端点与 Hermes/OpenClaw 插件集成
- Cloud 支持按会话的 Android、专属 iPhone 托管与浏览器实时画面

## 适用场景

- 让编码 agent 代我在真实手机上完成操作（如叫车、订咖啡）
- 在云端 Android/iPhone 上自动化测试自家 App
- 用脚本逐行读取并处理 iPhone 收到的 iMessage

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Enable Claude Code, Codex, or any agent to use your real phone. The agent can
> L60: **MCP:** add `https://mcp.phone-harness.com/mcp` to any MCP client (setup). Cloud Android and iPhone only for now.
> L140: - **iPhone:** captures the iPhone Mirroring window, reads it with Apple's Vision OCR, and sends taps, swipes and t

## 星数曲线

```mermaid
xychart-beta
    title "phone-harness/phone-harness 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5291 --> 7927
    line [5510, 5593, 5810, 5913, 6090, 6325, 6433, 6529, 6614, 6683, 6749, 6779, 6811, 6847, 7122, 7181, 7222, 7248, 7326, 7436, 7469, 7534, 7577, 7616, 7638, 7680, 7708]
```

2026-11-24 5,510 → 2026-12-23 7,708（+2,198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `97fb58df494f` · [字段定义](../../DATASET.md)*
