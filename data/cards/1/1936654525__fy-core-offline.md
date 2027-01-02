# 1936654525/fy-core-offline

⭐ 17 · 推送 2026-12-29 · [GitHub](https://github.com/1936654525/fy-core-offline) · [官网](https://1936654525.github.io/lbapi-fy/) · 个人维护 · 中文 README

**为本地 AI 编程客户端注入技能/人格层的桌面工具**

以 Windows 桌面程序形式发布（Releases 下载压缩包运行），向 Codex、Claude 等本地 AI 客户端写入接入文件，注入 FY 的技能与人格层，使用户可通过验证词 `FY` 确认接入生效；提供一键接入、完整性检查、打开接入文件夹与完全撤销功能，接入文件保存在本机。当前版本提供 Codex / Claude 两个操作面板，同时覆盖 DeepSeek、Hermes、ZCode、WorkBuddy 客户端。配套推荐第三方 API 中转服务，README 声明与各模型官方无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键接入/检查/撤销在单窗口完成，接入文件保存在本机
- 验证词 `FY` 用于确认接入是否生效
- 支持 6 个本地 AI 客户端，Codex / Claude 有专属面板
- 支持显式技能调用语法（需求开头加「使用技能」）

## 适用场景

- 为本地 Codex / Claude 客户端替换默认提示词约束
- 需要可随时一键撤销的客户端接入管理
- 配合配套 API 中转的无审查模型一起使用

## 场景标签

 · 领域:AI 客户端工具/提示词工程

## 证据(README 行号)

> L20: FY Core Offline 是一个本地运行的 AI 客户端破甲工具：把 FY 的技能 / 人格层注入本地客户端，让 Codex、Claude 等 AI 编程客户端在默认提示词之外工作。
> L26: - **一键接入**：Codex / Claude 双面板，执行接入、重启客户端
> L33: 客户端支持：Codex、Claude、DeepSeek、Hermes、ZCode、WorkBuddy。

## 星数曲线

```mermaid
xychart-beta
    title "1936654525/fy-core-offline 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-30 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6c2c7475ee7c` · [字段定义](../../DATASET.md)*
