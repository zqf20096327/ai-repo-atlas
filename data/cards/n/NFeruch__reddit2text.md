# NFeruch/reddit2text

⭐ 128 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/NFeruch/reddit2text) · 个人维护

**把 Reddit 帖子转成文本/JSON/CSV 的 Python 工具库**

基于 PRAW 的 Python 库：输入 Reddit 帖子 URL，输出保留评论层级的纯文本、嵌套 JSON、扁平 CSV 或关系型双表 CSV，支持限制评论深度、批量处理多个 URL、保存到磁盘，JSON 输出含 ISO 8601 UTC 时间戳。在本地运行，需使用者自备已获批准的只读 Reddit API 凭据。⚠️ Reddit 公共 Data API 停止接受新申请，项目处于维护模式，无凭据的新用户无法使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种输出格式：txt / 嵌套 JSON / 扁平 CSV / 关系型双表 CSV
- 保留讨论层级结构，支持 max_comment_depth 深度限制
- 支持批量 URL 处理与结果落盘，凭据经环境变量/.env/构造参数配置
- 离线测试使用合成数据，无需 Reddit 凭据

## 适用场景

- 把 Reddit 讨论串导出为结构化文本数据
- 为语料构建导出带元数据和嵌套评论的 JSON
- 导出关系型 CSV 供数据库或分析表关联使用

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Turn Reddit threads into readable text and structured data.**
> L11: shared API credentials: just a Python library powered by PRAW.

## 星数曲线

```mermaid
xychart-beta
    title "NFeruch/reddit2text 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 126 --> 129
    line [127, 128, 128]
```

2026-11-27 127 → 2026-12-26 128（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `6c36862b6fe4` · [字段定义](../../DATASET.md)*
