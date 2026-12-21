# RavanaYogan/nyabagam

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/RavanaYogan/nyabagam) · [官网](https://ravanayogan.github.io/projects/#nyabagam) · 个人维护

**本地优先的个人日记：用自己的日记条目回答关于过去的问题**

本地运行的私有日记应用（Next.js + SQLite + Gemini）：写入一段日记后自动抽取标题、摘要、标签和事件（花费、人物、地点），并可就过去提问。数字统计类问题由离线 SQL 直接回答、不经模型；需解读的问题才交给模型，且答案附来源条目链接。条目以纯 Markdown 文件存储，数据库可重建，git 兼作备份与同步。无账户、无托管服务器，API key 只在服务端读取。无 key 时日记核心功能仍可离线使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分类回答机制：数字类问题走 SQL，解读类问题走模型并附来源条目
- 每条日记为纯 Markdown 文件，git 作为备份与同步机制
- Gemini 语音转写：录音或上传音频逐字转为文字并入条目
- 提供 Windows 桌面安装包，本地端口 127.0.0.1 运行

## 适用场景

- 用自然语言查询自己过去的花费、见过的人、去过的地方
- 写日记后自动获得摘要、标签与事件抽取
- 以纯文本文件长期保存日记并用 git 同步多台设备
- 录音口述日记并自动转写入档

## 场景标签

`RAG` `知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L5: A private diary that answers questions about itself. Write a paragraph about
> L11: It runs entirely on your machine. Nothing is hosted, there is no account, and
> L25: - Only questions that genuinely need reading and interpretation reach a model,

## 星数曲线

```mermaid
xychart-beta
    title "RavanaYogan/nyabagam 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a3826cfa7f47` · [字段定义](../../DATASET.md)*
