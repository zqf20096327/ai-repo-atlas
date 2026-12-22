# uxgnod/yaf

⭐ 23 · TypeScript · AGPL-3.0 · 推送 2026-11-18 · [GitHub](https://github.com/uxgnod/yaf) · 个人维护 · 中文 README

**可自部署在 Cloudflare 免费套餐上的开源 flomo 替代笔记应用**

yaf 是部署于 Cloudflare Workers（免费套餐即可运行）的快速记录备忘应用，数据存放在用户自己的 Cloudflare 账户中，AGPL-3.0 许可。AI 机制包括：混合搜索（D1 FTS5 关键词 + bge-m3 语义向量，RRF 合并）、按计划生成带引用的 Insights 复盘报告、内置 MCP 服务器供 AI 助手读写备忘、作用域 API token 与 yaf CLI。支持微信图片/语音采集、嵌套标签、热力图、Markdown 导出。作者标注项目仍在进行中，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合搜索：关键词（FTS5 + 中文分词）与语义（bge-m3 + Vectorize）经 RRF 合并，多语言检索
- Insights 定时复盘备忘并生成带日期引用的 Markdown 报告
- 内置 MCP 服务器，提供 search_memos/add_memo 等 6 个工具
- 微信采集（实验性）：图片与语音消息转为备忘，语音保留转写

## 适用场景

- 自部署一个数据在自己 Cloudflare 账户里的快速备忘工具
- 用语义搜索找回用不同措辞写下的旧笔记
- 让 AI 助手通过 MCP 直接搜索和写入备忘
- 按日/周/月计划让 AI 汇总备忘中的主题与待办

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: **yaf is an open-source, self-hosted clone of flomo**, the quick-capture memo app. It runs on Cloudflare, works on t
> L14: - **AI-native**:
> L101: - Hybrid search: keywords (D1 FTS5 + Chinese word segmentation) + semantics (Workers AI `bge-m3` + Vectorize), mer

## 星数曲线

```mermaid
xychart-beta
    title "uxgnod/yaf 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-22"]
    y-axis "stars" 15 --> 24
    line [16, 17, 18, 20, 21, 22, 23, 23]
```

2026-11-23 16 → 2026-12-22 23（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `11ff4d3daf37` · [字段定义](../../DATASET.md)*
