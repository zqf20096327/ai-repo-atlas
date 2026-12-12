# yangyang0507/starepo

⭐ 35 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/yangyang0507/starepo) · 个人维护 · 中文 README

**对 GitHub 星标仓库做本地语义搜索的 CLI 工具**

starepo 是一个 Node.js CLI，用于同步用户的 GitHub 星标仓库到本地 LanceDB，并用本地嵌入模型（Xenova/bge-m3 量化版）生成向量，支持关键词、向量与混合三种检索模式及交互式浏览界面。数据全部本地存储，通过 GitHub Device Flow 认证，无需手动管理 token。首次同步时每仓库嵌入生成约 0.5 秒，1000+ 星标约需 10 分钟；2.0 版要求 Node.js 22.12+，移除了 serve 模式，agent 侧改由 CLI 与 skill 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级检索：LanceDB 全文、本地向量（bge-m3 q8）、RRF 混合排序
- GitHub Device Flow 认证，零配置免 token
- 数据本地存储于 LanceDB，无编译要求
- 支持英中等多语言自然语言查询

## 适用场景

- 用自然语言在数千个星标仓库里找回某个项目
- 按语言、星数、时间等条件筛选和排序星标列表
- 让 Claude Code/Cursor 等 agent 直接检索我的 GitHub stars

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: - 🔍 **Semantic Search** - Natural language queries powered by local embeddings
> L218: - Local embeddings via quantized `Xenova/bge-m3` q8 (1024-dim, about 550 MB cached on first use)
> L222: **L3: Hybrid Search**

## 星数曲线

```mermaid
xychart-beta
    title "yangyang0507/starepo 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-11-28", "2026-12-12"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-13 34 → 2026-12-12 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `43cd2ee344e0` · [字段定义](../../DATASET.md)*
