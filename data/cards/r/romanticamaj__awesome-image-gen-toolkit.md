# romanticamaj/awesome-image-gen-toolkit

⭐ 8 · CC0-1.0 · 推送 2026-12-17 · [GitHub](https://github.com/romanticamaj/awesome-image-gen-toolkit) · [官网](https://github.com/romanticamaj/awesome-hub-gh) · 个人维护 · 中文 README

**按任务索引的开源图像生成/编辑工具清单，供开发者与 agent 检索**

任务索引、机器可读的开源图像生成、编辑与训练工具地图：按生成 UI、模型库、控制条件、指令/修复编辑、LoRA 微调等任务组织条目，每条附许可证分级、agent 就绪标记与每周经 GitHub API 刷新的星数。整份清单以单个 JSON 文件（tools.json）发布并附 schema，供 agent 直接读取而非抓取页面；含 watch/deprecated 状态表与 CC0-1.0 许可声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 条目带任务标签、许可证分级与 agent 接口标记（skill/MCP/CLI/库/插件）
- 整份清单为单一 JSON 文件，附 JSON schema，可直接供 agent 消费
- 维护 watch/deprecated 状态表，跟踪项目推送停滞情况
- 每周经 GitHub API 刷新星数与状态

## 适用场景

- 让 agent 读取 tools.json 按任务筛选可安装的图像生成工具
- 选型时快速核对工具的许可证类别与商业使用条件
- 查看哪些图像生成项目已停滞或废弃

## 场景标签

`精选清单` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: A **task-indexed, machine-readable** map of open-source tools. Every entry is verified against its source, carries l
> L102: The whole list is one JSON file — point your agent at it instead of scraping this page.

## 星数曲线

```mermaid
xychart-beta
    title "romanticamaj/awesome-image-gen-toolkit 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 4 --> 9
    line [5, 8, 8]
```

2026-12-18 5 → 2026-12-24 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `430be2eb1d43` · [字段定义](../../DATASET.md)*
