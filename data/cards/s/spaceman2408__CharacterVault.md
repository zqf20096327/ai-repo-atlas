# spaceman2408/CharacterVault

⭐ 31 · TypeScript · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/spaceman2408/CharacterVault) · [官网](https://charactervault.app/) · 个人维护

**浏览器端角色卡与Lorebook编辑器，可选AI辅助写作**

CharacterVault 是一个在浏览器中创建、编辑和管理角色扮演角色卡与 Lorebook 的工具，兼容 SillyTavern 的 V2/V3 卡片格式。核心功能为完整卡片编辑器、Lorebook 编辑器与递归映射、PNG/JSON 导入导出、快照与 ZIP 备份，数据仅存于浏览器 IndexedDB。AI 功能全部可选且自带密钥（bring-your-own-key）：包括 Orion 聊天助手、可审阅 diff 的 AI Agent、文本工具栏与整卡生成工作室，通过任意 OpenAI 兼容端点接入，本产品自身不设 AI 服务器。无需服务器或账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 V2/V3 全字段卡片编辑与 SillyTavern 格式的 Lorebook 及递归映射
- AI 功能全部可选：Agent 写卡、文本增强工具栏、从概念生成整卡
- 数据本地存储于浏览器 IndexedDB，支持快照对比与 ZIP 备份恢复
- 提供在线版、源码运行与 Docker 部署三种使用方式

## 适用场景

- 在浏览器里编辑和管理 SillyTavern 角色卡与 Lorebook
- 用 AI 辅助补写、改写或从标签生成角色卡
- 批量整理角色库并备份迁移到新环境

## 场景标签

`AI 写作` `知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L23: - **Full card editor**: every V2/V3 field, including description, personality, scenario, greetings, example dialogu
> L58: Every AI feature is optional. The editor, lorebooks, import, export, and snapshots all work without it.
> L60: To turn AI on, add any OpenAI-compatible endpoint in **Settings → AI Config**. Presets are included for NanoGPT (wi

## 星数曲线

```mermaid
xychart-beta
    title "spaceman2408/CharacterVault 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-21"]
    y-axis "stars" 26 --> 32
    line [27, 28, 29, 30, 31, 31]
```

2026-11-22 27 → 2026-12-21 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `593855a28d6e` · [字段定义](../../DATASET.md)*
