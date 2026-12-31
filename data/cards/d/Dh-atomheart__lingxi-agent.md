# Dh-atomheart/lingxi-agent

⭐ 66 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Dh-atomheart/lingxi-agent) · 个人维护 · 中文 README

**本地优先的个人 AI 助手：记忆存 SQLite，本地运行**

跑在用户自己电脑上的个人 AI 助手：以一百多行 Python 构建的思考-行动循环为核心，记忆为语义、情景、程序三层结构，落在本机单个 SQLite 文件中。通过环境变量配置模型 provider 的 API key，key 不出本机；提供终端、浏览器控制台与 Tauri 桌面端三种界面，并接入语音、Telegram、Discord、微信、飞书、WhatsApp 等通道。内置确定性用例与模型评判并存的评测发布闸门，每回合输出用量与 trace。桌面端安装包处于开发者预览阶段，仍需本机 checkout 与虚拟环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记忆为单个 SQLite 文件，可查看、删除、迁移
- 终端/浏览器/Tauri 桌面端共用同一本地循环
- 支持 MCP：Windows computer use 与 Playwright 浏览器控制
- 每回合生成用量记录与 trace，评测闸门管控发布

## 适用场景

- 在自己电脑上运行一个不外传 key 的 AI 助手
- 让助手跨会话记住个人信息并在对话中召回
- 通过 MCP 让助手操作电脑与浏览器
- 用中文或英文界面与助手交互

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **你自己的 AI 助手，跑在你自己的电脑上。**
> L33: |**骨架**|终端、浏览器、语音、Telegram、Discord、微信、飞书、WhatsApp，围着同一个循环|
> L35: |**记忆**|语义、情景、程序三层；一个闸门决定要不要记，一次整理决定留下什么|

## 星数曲线

```mermaid
xychart-beta
    title "Dh-atomheart/lingxi-agent 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 71
    line [15, 30, 32, 52, 66, 66]
```

2026-12-25 15 → 2026-12-31 66（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4927adb501ad` · [字段定义](../../DATASET.md)*
