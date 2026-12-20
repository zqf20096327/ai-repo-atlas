# marceloeatworld/hyprland-ai-skill

⭐ 12 · Shell · 推送 2026-12-19 · [GitHub](https://github.com/marceloeatworld/hyprland-ai-skill) · 个人维护

**为 AI 编码助手提供每日自动更新的 Hyprland wiki 文档**

将 Hyprland 官方 wiki 全文打包为符合 Agent Skills 标准（SKILL.md）的技能目录：SKILL.md 充当路由表，把主题映射到 references/ 目录中的完整 wiki markdown，并提供在线抓取的回退 URL。GitHub Actions 每日克隆 hyprland-wiki 重新生成参考文件，用户通过 git pull 或安装脚本更新。覆盖配置、hyprctl、Hypr 生态工具、NixOS、排障与插件开发等主题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 路由表将主题映射到参考文件并提供回退 URL
- references/ 收录 wiki 完整原始 markdown，非摘要
- GitHub Actions 每日自动从官方 wiki 重新生成内容
- 提供 install.sh 支持多工具的目录安装

## 适用场景

- 让编码助手准确回答 Hyprland 配置与快捷键问题
- 查阅窗口规则、多显示器设置等配置方法
- 排查 Hyprland 崩溃、性能与 Nvidia 相关问题

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Auto-updated Hyprland documentation for AI coding assistants.
> L62: The `SKILL.md` file acts as a routing table: it maps topics to reference files and provides fallback URLs for live 
> L64: The `references/` directory contains the **full unmodified markdown** from the Hyprland wiki — not summaries.

## 星数曲线

```mermaid
xychart-beta
    title "marceloeatworld/hyprland-ai-skill 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-18", "2026-12-20"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-02 10 → 2026-12-20 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3c1e4e9ea979` · [字段定义](../../DATASET.md)*
