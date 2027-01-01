# stlin256/DSH-Harmony

⭐ 33 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/stlin256/DSH-Harmony) · [官网](https://stlin256.github.io/DSH-Harmony/) · 个人维护 · 中文 README

**为手机重新设计的 DeepSeek Harness HarmonyOS 原生客户端**

将 DeepSeek Harness 的工作空间、会话、工具调用与实时输出带到 HarmonyOS 的原生 ArkUI/ArkTS 客户端。覆盖会话与浮动任务计划、子代理谱系展示、工作区文件只读预览、单次工具调用审批、插件管理、自动化任务、分级系统通知与桌面服务卡片。登录支持 Harness 原生地址与可选 Passkey。App 以社区版 HAP 分发（需自行签名或源码构建），需自建 DSH 服务并安装配套插件，版本要求 DSH 0.4.0-rc.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 ArkUI 工作空间：会话、模型选择、权限、文件预览与插件统一管理
- 单次授权只放行当前工具调用的审批机制
- 任务完成/失败/等待确认的分级 HarmonyOS 通知与桌面服务卡片
- 自动化任务集中管理（每日巡检、每周整理、发布同步）

## 适用场景

- 在 HarmonyOS 手机上查看和推进 DeepSeek Harness 的会话与工具调用
- 通过审批确认控制高风险操作，再交由 Agent 读取文件、运行命令
- 用桌面卡片和通知随时掌握后台任务状态

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  把 DeepSeek Harness 装进 HarmonyOS
> L23: DSH Harmony 将 DeepSeek Harness 的工作空间、会话、工具调用和实时输出带到 HarmonyOS，并以 ArkUI 构建为触控、键盘、安全区与系统返回重新设计的原生界面。
> L78: > **版本要求**　App `0.5.1` 搭配插件 `0.5.1`，仅支持 DeepSeek Harness（DSH）`0.4.0-rc.1`。升级前请先核对 DSH 版本。

## 星数曲线

```mermaid
xychart-beta
    title "stlin256/DSH-Harmony 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 24 --> 35
    line [25, 26, 27, 28, 29, 33, 34, 33]
```

2026-12-03 25 → 2027-01-01 33（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e89c82be6fec` · [字段定义](../../DATASET.md)*
