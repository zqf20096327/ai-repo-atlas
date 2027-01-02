# JoyYou19/Corelamo

⭐ 18 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/JoyYou19/Corelamo) · [官网](https://cloudputer.com/corelamo) · 组织维护

**面向开发者的 Rust 全文与向量搜索数据库，HTTP 存取 JSON 文档**

用 Rust 编写的文档导向全文数据库，以单进程提供词项搜索、向量搜索与内置嵌入模型，无需独立的向量库或模型服务器。查询支持短语、通配符、模糊匹配及 AND/OR/NOT 组合，可过滤、排序、高亮；标记 $vector 的字段后台自动嵌入，文本与向量结果合并返回。另支持文档间链接与最短路径、聚合、备份、角色用户和 Prometheus 指标。当前为 0.1 版，API 与磁盘文件仍可能变动，默认写入不强制落盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单进程内含全文搜索、向量搜索与嵌入模型（默认 bge-m3，100+ 语言）
- 混合查询：词项/短语/通配/模糊与 AND/OR/NOT 组合，文本与向量结果自动合并
- 文档链接与最短路径查找、聚合、全量/增量备份、角色权限、Prometheus 端点
- 提供 shell/PowerShell 安装脚本、Docker 镜像与 cargo 源码构建

## 适用场景

- 存入 JSON 文档后用 HTTP 做全文检索
- 对文本字段做语义/向量搜索并与关键词结果融合
- 需要在文档间建立链接并查找关系的搜索场景

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: Corelamo is a new-generation, document-oriented full-text database written entirely in Rust. You put JSON documents 
> L5: Everything runs in one process: word search, vector search and the embedding models. You don't need a separate vecto
> L76: If you mark a text field with `"$vector": true`, Corelamo embeds it in the background and you can search it by mean

## 星数曲线

```mermaid
xychart-beta
    title "JoyYou19/Corelamo 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 19
    line [15, 18, 18]
```

2026-12-31 15 → 2027-01-02 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5e6141f35644` · [字段定义](../../DATASET.md)*
