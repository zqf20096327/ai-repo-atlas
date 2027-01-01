# hjxcloud-tech/dsh-harness

⭐ 46 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/hjxcloud-tech/dsh-harness) · [官网](https://community.obsidian.md/plugins/dsh-harness) · 个人维护 · 中文 README

**在 Obsidian 中嵌入并管理 DeepSeek Harness 的桌面插件**

面向 Obsidian 桌面版的插件：内嵌原生 DSH（DeepSeek Harness）Web UI，提供 DSH 的安装、服务启停、更新、备份等管理功能，并支持多实例与外部实例接入；通过桥接层实现 Obsidian 与 DSH 之间的文字选区（仅路径/行列）、笔记文件、`[[wikilink]]` 与快捷键双向互通，不修改 DSH 源码。需 Obsidian v1.7.2+，DSH 支持版本范围 0.1.5-rc.1–0.3.0-rc.5；Linux 为预览状态且未经真实硬件验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌原生 DSH Web UI，主题跟随，0.5×–2.0× 缩放
- DSH 管理器：一键安装（自动准备 Node/git/pnpm）、服务控制、备份与修复
- 双向桥接：选区/笔记/文件卡片/快捷键，带权限开关与会话级作用域
- 支持外部 DSH 实例连接与按 vault 隔离的独立实例

## 适用场景

- 在 Obsidian 笔记库中直接使用 DSH 对话界面
- 一键安装并管理本机 DSH 服务与更新
- 把 Obsidian 笔记作为上下文发给 DSH 处理

## 场景标签

`知识库管理` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: **DSH for Obsidian: embedded native DSH Web UI, integrated DSH management, multi-instance control, and two-way DSH–
> L18: DSH for Obsidian is a desktop plugin that embeds the native DeepSeek Harness (DSH) Web UI in Obsidian, integrates D
> L41: - A model API key for DSH (DeepSeek by default; any OpenAI/Anthropic-compatible endpoint or a local model also work

## 星数曲线

```mermaid
xychart-beta
    title "hjxcloud-tech/dsh-harness 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 42 --> 47
    line [43, 45, 46, 46]
```

2026-12-21 43 → 2027-01-01 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4496311f7ae7` · [字段定义](../../DATASET.md)*
