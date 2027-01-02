# xjyzs/Operator-on-Android

⭐ 39 · Kotlin · MIT · 推送 2026-12-18 · [GitHub](https://github.com/xjyzs/Operator-on-Android) · [官网](https://self.xjyzs.tech/Operator-on-Android/) · 个人维护 · 中文 README

**用 JS 代码操控 Android 手机的后台 AI Agent**

Android 端 GUI Agent 应用：AI 通过编写 JavaScript 调用 ui 对象（tap/observe/wait 等）在隔离虚拟屏上操作手机，单次推理可完成多步界面操作，减少与大模型的交互轮次；截图带点击落点标注与界面变化 diff 以辅助模型修正。支持 Shizuku 与 Root 两种授权方式，无需 Root 可运行；提供虚拟屏实时预览、Android 16+ 状态胶囊提醒与远程管理。通过 Releases 下载 APK 安装，配置权限与模型提供商后使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 编写 JS 脚本操作界面，一轮完成滚动查找、文本校验、点击等多步操作
- 虚拟屏后台运行，不占用主屏
- 截图自动标注上次点击落点并支持屏幕标尺，界面变化生成增量 diff
- 兼容任何支持识图的 chat/completions API

## 适用场景

- 让 AI 代我在 GitHub 找热点并整理进文件
- 后台并行执行比价凑单、日期推算等任务
- 无 Root 设备上通过 Shizuku 授权自动化手机操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Operator - 能后台操作手机的 AI Agent
> L32: - AI 通过编写 JavaScript 调用 `ui` 对象，单次推理即可完成"滚动查找 -> 文本校验 -> 点击 -> 等待加载", 大幅减少大模型交互轮次
> L89: A: 本工具支持 绝大多数 **chat/completions**的 API, 只要模型支持 **视觉**(识图)即可

## 星数曲线

```mermaid
xychart-beta
    title "xjyzs/Operator-on-Android 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 34 --> 40
    line [35, 36, 37, 38, 39, 39]
```

2026-12-03 35 → 2027-01-02 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b2631b37cb8e` · [字段定义](../../DATASET.md)*
