# yaren-atici/can-i-use-this-data

⭐ 3 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yaren-atici/can-i-use-this-data) · [官网](https://yaren-atici.github.io/can-i-use-this-data/) · 个人维护

**浏览器本地检测数据文件可用性的工具**

纯浏览器端的数据文件体检工具：拖入 CSV、Excel、JSON、Parquet、PDF 或 zip，说明使用目的，得到可用/需检查/不可用的结论与理由。内置 20 项表格检查，覆盖时间覆盖、缺失值、一致性、来源与许可适配；文件不上传服务器。列名自然语言搜索用 potion-multilingual-128M 词向量与排序模型，模型压缩到约 17 MB 供浏览器加载。局限：不能证明数据真实、非英语列名搜索较弱、PDF 仅读文本、文件超 200 MB 无法处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 项表格检查：时间覆盖、缺失值、一致性、来源、许可适配
- 全程浏览器本地运行，无服务器，文件不上传
- 词向量列名搜索支持九种语言，模型约 17 MB
- 基准测试：152 个文件上 358 个问题答对 94%

## 适用场景

- 下载公开数据集后先检查日期缺失与格式问题再决定是否使用
- 处理不允许上传到外部服务的敏感数据文件
- 不确定某列含义时用自然语言找对应列

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: There is no server. The browser reads the file, and nothing from it is sent anywhere. That is the main reason to us
> L29: You can write "air pollution" or "hava kirliliği" and the page suggests the column `pm10`. This part is machine lea

## 星数曲线

```mermaid
xychart-beta
    title "yaren-atici/can-i-use-this-data 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-28 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8e85c4f7345a` · [字段定义](../../DATASET.md)*
