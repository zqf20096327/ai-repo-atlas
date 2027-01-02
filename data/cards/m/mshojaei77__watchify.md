# mshojaei77/watchify

⭐ 18 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mshojaei77/watchify) · 个人维护

**自托管影视动漫追踪与发现工具，本地语义推荐**

自托管的影视/剧集/动漫追踪与发现应用：记录评分与观看状态、维护片库与待看清单、支持 IMDb 评分导入同步与语义搜索。推荐路径保持本地：结构化目录检索、本地 MiniLM 嵌入模型、个人评分/观看信号与显式偏好组合生成推荐，画像与 pgvector 嵌入存于本地 PostgreSQL。明确不做流媒体或视频播放，不提供逐集进度追踪；基础追踪功能无需下载模型权重。通过 Docker Compose 构建，无云端数据库或付费服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MiniLM 嵌入驱动的语义搜索与推荐，推理默认在 CPU
- Cinema DNA：可查看并编辑从评分与偏好推断的兴趣画像
- IMDb 评分导入与同步，导入前可预览且带修订校验
- 本地只读 MCP 工具，向同主机 MCP 客户端暴露目录与推荐上下文

## 适用场景

- 在私有服务器上集中管理看过的和想看的影视条目
- 把 IMDb 评分历史导入并获得个性化推荐
- 按语义相似度浏览和检索本地片库

## 场景标签

`语义搜索` `推荐系统` · 领域:知识与检索

## 证据(README 行号)

> L83: Basic tracking and local catalog use do not require downloaded model weights. To enable local semantic embeddings, 
> L38: Watchify keeps the recommendation path local. It combines structured catalog retrieval, a locally provisioned MiniL

## 星数曲线

```mermaid
xychart-beta
    title "mshojaei77/watchify 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-31 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `0e6f2810d542` · [字段定义](../../DATASET.md)*
