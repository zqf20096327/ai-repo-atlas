# hjxcloud-tech/dsh-harness

⭐ 46 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/hjxcloud-tech/dsh-harness) · [官网](https://community.obsidian.md/plugins/dsh-harness) · 组织维护 · 中文 README

**在 Obsidian 内嵌并管理 DeepSeek Harness 的桌面插件**

一个 Obsidian 桌面插件：将 DeepSeek Harness（DSH）Web UI 原生嵌入 Obsidian 面板，提供 DSH 安装、服务启停、更新与备份等管理功能，支持多实例控制（每 vault 独立 DSH_HOME 与端口）与外部实例接入。桥接层实现 Obsidian 与 DSH 的双向联动：选区与笔记路径发送、`@` 笔记推荐、文件卡片在 Obsidian 中打开、快捷键透传。不修改 DSH 源码；插件层无遥测、无第三方中继。仅支持桌面端，Linux 为预览状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装/检测 DSH 并自动准备匹配的 Node、git、pnpm
- 多实例控制：每 vault 独立 DSH_HOME 与端口，支持外部 DSH 只读接入
- 双向桥接：选区/笔记路径发送、`@` 笔记推荐、DSH 文件卡片在 Obsidian 打开、快捷键透传
- 备份修复、更新渠道（stable/rc/beta/alpha）与启动诊断

## 适用场景

- 在 Obsidian 笔记库中直接使用 DSH 对话界面
- 为不同 vault 配置隔离的 DSH 实例与数据目录
- 让 DSH 会话引用当前笔记并在 Obsidian 中打开 DSH 产出的文件

## 场景标签

 · 领域:笔记工具/开发工具集成

## 证据(README 行号)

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `20d401ffbeb0` · [字段定义](../../DATASET.md)*
