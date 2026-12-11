# Ricardo-Kaslana/MicroScritt

⭐ 3 · Dart · MIT · 推送 2026-11-26 · [GitHub](https://github.com/Ricardo-Kaslana/MicroScritt) · 个人维护 · 中文 README

**移动端优先、本地优先的 AI 角色扮演聊天应用**

纯客户端 Flutter 构建的角色扮演与创作工作台，无账号、无自有后端、无遥测，数据与任务编排留在用户设备上，LLM 推理与生图由用户自行配置的第三方 API 完成。功能覆盖 OpenAI 兼容与 Anthropic 双协议的多 provider 管理、SillyTavern 角色卡与世界书兼容、长上下文压缩与 token 检查、AI 制卡工作台、JSON 插件生图、QuickJS Hook 扩展及 .msarc 归档迁移。主要维护 Android 与 Windows 平台，界面目前仅简体中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容与 Anthropic 双协议 provider 分组管理，含流式输出与用量统计
- 兼容 SillyTavern V1/V2/V3 角色卡与 World Info，支持 JSON/PNG 导入导出
- 统一上下文管线：角色设定、世界书、长期记忆、技能、附件与压缩摘要
- 生图统一使用单文件 JSON 插件，内置 OpenAI 兼容网关与 NovelAI 协议插件

## 适用场景

- 在手机上与自配 API 的 LLM 进行角色扮演对话
- 导入 SillyTavern 角色卡与世界书开展创作
- 通过对话生成和优化角色卡与头像提示词
- 对会话数据做本地归档、导出与跨设备迁移

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: 移动端优先、本地优先的 AI 角色扮演与创作工作台。基于纯客户端 Flutter,无账号、无项目自有后端、无遥测;数据与任务编排留在你的设备上,LLM 推理和云端生图则由你配置的第三方 API 完成。
> L171: A mobile-first, local-first AI roleplay and creative-writing workspace. Built as a client-only Flutter app with no
> L21: - **对话与模型**:OpenAI 兼容与 Anthropic 双协议,provider 分组管理端点和模型;流式输出、七档推理等级、逐模型上下文与输出限制、连接测试和用量统计。

## 星数曲线

```mermaid
xychart-beta
    title "Ricardo-Kaslana/MicroScritt 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e721e2f28c8e` · [字段定义](../../DATASET.md)*
