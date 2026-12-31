# moonoops/Droy

⭐ 321 · Java · AGPL-3.0 · 推送 2026-10-31 · [GitHub](https://github.com/moonoops/Droy) · 个人维护 · 中文 README

**安卓手机上的 AI 助手：陪伴对话与自动操作手机任务**

基于 DeepSeek Harness 构建的开源 Android AI 助手，提供陪伴聊天（多个 companion，各自独立记忆与模型）、手机任务执行（Agent 规划步骤，通过 Android Use 检查页面、点击、滑动、输入文本）与屏上宠物进度气泡。运行时随 APK 安装在手机上，设置后可脱离电脑运行；记忆用 MemOS 模块本地存储，语音识别在本机完成，模型服务由用户自选并填入 API key。需 ARM64、Android 11 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 通过 Android Use 检查页面、点击、滑动并输入文本完成手机任务
- 陪伴聊天支持多 companion，独立记忆与各自模型，可后台搜索并回传结果
- 记忆使用 MemOS 模块本地存储与检索，无云同步
- 支持 Skills、插件、MCP 与通过 DSH 的自动化扩展

## 适用场景

- 用自然语言让 Agent 代我操作手机 App（打开应用、点按、输入）
- 和带记忆的 AI 陪伴角色日常聊天
- 设置应用通知规则、过滤广告并提醒重要消息

## 场景标签

`AI 助手` `语音识别` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: Droy is an open-source Android AI assistant for conversation, research and phone tasks.
> L38: Describe what you want to do in Tasks. The agent plans the steps, uses Android Use to inspect pages, tap, swipe and

## 星数曲线

```mermaid
xychart-beta
    title "moonoops/Droy 星数(近 11 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 315 --> 365
    line [357, 359, 360, 361, 330, 329, 330, 319, 320, 321, 321]
```

2026-12-09 357 → 2026-12-31 321（-36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fd6554c83619` · [字段定义](../../DATASET.md)*
