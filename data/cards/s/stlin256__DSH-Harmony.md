# stlin256/DSH-Harmony

⭐ 34 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/stlin256/DSH-Harmony) · [官网](https://stlin256.github.io/DSH-Harmony/) · 个人维护

**DeepSeek Harness 的鸿蒙原生客户端：手机上管理会话与工具调用**

以 ArkUI/ArkTS 构建的 DeepSeek Harness（DSH）HarmonyOS 原生客户端，将工作空间、会话、工具调用与实时输出迁移到手机，覆盖权限审批、子代理会话、只读文件预览、插件管理、自动化任务、分级通知与桌面服务卡片。需自建 DSH 服务并通过 @dsh-harmony/plugin 插件连接，App 版本与插件、DSH 版本存在对应约束（0.5.1 搭配 DSH 0.4.0-rc.1）。社区版 HAP 从 HAP Store 或 GitHub Releases 分发，需重新签名或从源码构建；AppGallery 版本尚在准备中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原生 ArkUI 工作空间：会话、工具调用、审批、文件预览、插件与自动化集中管理
- 单次授权只放行当前工具调用，高风险操作展示范围与影响
- 按级别发送 HarmonyOS 通知并支持 Push Kit 即时推送与桌面服务卡片
- 登录支持 Harness 原生连接与可选 Passkey（需 FIDO2 ACL 显式构建）

## 适用场景

- 在 HarmonyOS 手机上远程操作自建的 DeepSeek Harness
- 移动端审批工具调用并查看执行差异与文件
- 通过通知与桌面卡片掌握后台任务状态

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L23: DSH Harmony 将 DeepSeek Harness 的工作空间、会话、工具调用和实时输出带到 HarmonyOS，并以 ArkUI 构建为触控、键盘、安全区与系统返回重新设计的原生界面。
> L78: > **版本要求**　App `0.5.1` 搭配插件 `0.5.1`，仅支持 DeepSeek Harness（DSH）`0.4.0-rc.1`。升级前请先核对 DSH 版本。

## 星数曲线

```mermaid
xychart-beta
    title "stlin256/DSH-Harmony 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 24 --> 35
    line [25, 26, 27, 28, 29, 33, 34, 33, 33]
```

2026-12-04 25 → 2027-01-02 33（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `200a380247b4` · [字段定义](../../DATASET.md)*
