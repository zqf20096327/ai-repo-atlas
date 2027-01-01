# Nana7mi0721/astrbot_plugin_quillplus

⭐ 10 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/Nana7mi0721/astrbot_plugin_quillplus) · 个人维护 · 中文 README

**AstrBot 角色扮演插件：世界书+角色卡+RAG+记忆注入**

面向 AstrBot 平台的角色扮演（RP）增强插件，将世界书、写作素材库、角色卡、文档 RAG、动态记忆与状态栏六个子系统组合成提示词注入流程：支持 SillyTavern Character Card V2/V3 格式导入导出、关键词与条件触发的世界书条目、FAISS 向量检索与 FTS5 词面匹配的混合记忆检索、好感度等状态栏结构化解析（六级降级），并提供用量记账、后台任务、跨入口会话组与上下文压缩。依赖 AstrBot >= 4.26.0 与 Python >= 3.10，图像卡片解析与本地向量计算依赖可选安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 SillyTavern Character Card V2/CCv3（PNG/CHARX/JSON）导入导出
- 世界书支持条件解锁、互斥组、延迟/粘性/冷却等触发规则
- FAISS+FTS5 混合检索的分层长期记忆与时间线索重排
- 状态栏 L1–L6 渐进降级解析并按平台方言自适应

## 适用场景

- 在 QQ 群里跑多角色隔离的长期剧情扮演
- 导入 SillyTavern 角色卡并绑定专属世界书
- 给角色绑定设定集文档做检索增强问答
- 统计各角色/模型的 Token 用量与费用

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L18: **QuillPlus (羽笔)** 是专为 AstrBot 设计的深度角色扮演（Role-Playing）增强核心引擎。
> L24: 1. **六合一全要素沉浸系统**：世界书、写作素材库、角色卡、文档 RAG、动态记忆、状态栏六大子系统协同运作，按需动态装配。
> L43: - **Python**: `>= 3.10`

## 星数曲线

```mermaid
xychart-beta
    title "Nana7mi0721/astrbot_plugin_quillplus 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `9cabaaba3f5b` · [字段定义](../../DATASET.md)*
