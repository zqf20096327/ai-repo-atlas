# kilolonion/agent-vscreen

⭐ 260 · Kotlin · MIT · 推送 2026-12-10 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**给 AI agent 用的安卓后台副屏：主屏不受干扰地代操作应用**

在 Android 手机上创建一个不可见的虚拟显示屏，供运行在手机、电脑或云端的 AI agent 打开并操作其他应用：支持点击、滑动、输入、按键及每步校验；主屏可同时正常使用，悬浮窗实时镜像并允许用户随时接管或中止。通过 vscreen CLI、MCP 或 HTTP 连接，本机仅监听 127.0.0.1，远程可经内置 Tailscale/SSH/隧道暴露；每个 agent 有独立 token 与权限表，高风险操作需生物识别/PIN 确认。需 Android 11+ 与 Shizuku 或 root。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在隔离虚拟显示屏上执行应用操作，不占用主屏与 adb
- 悬浮窗实时镜像并支持长按接管/交还的人机协同控制
- 每 agent 独立 token 与 6 行权限表，支付等高风险动作需生物/PIN 确认
- 本机 OCR（PP-OCRv6/ML Kit）提供屏幕感知与变更报告

## 适用场景

- 让手机上的 agent 在后台替我操作应用，同时继续用主屏
- 电脑或云端的 agent 远程操控安卓手机上的应用
- 多 agent 同时驱动后台屏并分别设置权限

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  MCP
> L46: - **Any agent, any model**: no AI model runs on the phone; anything speaking CLI, MCP, or HTTP can connect.

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 42 --> 279
    line [61, 65, 67, 78, 107, 125, 131, 152, 155, 162, 164, 171, 172, 178, 191, 196, 208, 210, 215, 216, 220, 226, 242, 246, 260, 260]
```

2026-11-12 61 → 2026-12-11 260（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `bf33b8ffb8a8` · [字段定义](../../DATASET.md)*
