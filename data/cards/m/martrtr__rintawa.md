# martrtr/rintawa

⭐ 32 · Rust · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/martrtr/rintawa) · 个人维护

**本地优先的交互式叙事世界运行时，以扩展与 AI 驱动**

Rintawa 是一个本地优先的运行时，用于承载由不可变 RTW 包组装的持久化世界（World）：核心负责包执行、所有者权限、有界扩展传输与原子化世界存储，产品行为与呈现交由扩展包实现。提供 SQLite 四表持久状态、沙箱 WASM 扩展执行、内容寻址安装与世界模板。Web 界面与应用包在 rtwKit 仓库单独开发，本仓库目前处于早期开发阶段，完整体验尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持久化世界：四表 SQLite 状态、有界单写者命令与原子变更集
- 沙箱 WASM 扩展执行，带精确作用域身份与显式能力声明
- RTW 包内容寻址安装与可移植世界模板
- CLI 支持安装 RTW 制品、创建隔离世界并启动组合

## 适用场景

- 构建有状态的角色扮演叙事世界
- 以扩展包方式开发世界内容与界面
- 本地运行和管理由 RTW 包组装的世界实例

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Rintawa is a local-first runtime for persistent Worlds assembled from immutable
> L33: the end-to-end character, Chat and AI experience is supplied by compatible

## 星数曲线

```mermaid
xychart-beta
    title "martrtr/rintawa 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-14", "2026-12-24", "2026-12-25"]
    y-axis "stars" 21 --> 33
    line [22, 23, 24, 23, 32]
```

2026-11-26 22 → 2026-12-25 32（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `60a7c5e3ed67` · [字段定义](../../DATASET.md)*
