# kilolonion/agent-vscreen

⭐ 226 · Kotlin · MIT · 推送 2026-12-05 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**给 AI agent 用的安卓后台虚拟副屏，主屏可继续使用**

在安卓手机上创建不可见的虚拟显示屏，AI agent（手机本地、电脑或云端）通过 vscreen CLI、MCP 或 HTTP 连接后，可在副屏上打开应用、点击、滑动、输入并逐步校验，主屏使用不受干扰；手机端不运行任何 AI 模型（L46），仅提供屏幕执行与感知层。内置浮窗实时镜像 agent 操作，长按可随时接管或停止；支持按 agent 的 token 与 6 档权限表、生物识别/PIN 确认高风险操作；感知层合并无障碍只读信息与端上 OCR（PP-OCRv6 / ML Kit）。需 Android 11+ 与 Shizuku 或 root 权限，提供 APK 安装及源码构建路径。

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

- 手机、电脑、云端的 agent 均可经 CLI / MCP / HTTP 连接
- 隔离虚拟屏后台执行，浮窗实时镜像并支持接管/停止
- 每 agent 独立 token 与权限表，支付等操作需生物识别/PIN 确认
- 端上 OCR（PP-OCRv6 / ML Kit）与屏幕变化报告

## 适用场景

- 让手机上的 agent 在后台操作应用而不打断我刷手机
- 把电脑或云端的 agent 接到手机上远程执行任务
- 给多个 agent 分配不同权限并逐次确认高风险动作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **A background second screen on your Android phone, for any AI agent: on the phone, on a computer or in the cloud.*
> L46: - **Any agent, any model**: no AI model runs on the phone; anything speaking CLI, MCP, or HTTP can connect.

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 24 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 32 --> 243
    line [49, 56, 61, 65, 67, 78, 107, 125, 131, 152, 155, 162, 164, 171, 172, 178, 191, 196, 208, 210, 215, 216, 220, 226]
```

2026-11-10 49 → 2026-12-06 226（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `675970870b7b` · [字段定义](../../DATASET.md)*
