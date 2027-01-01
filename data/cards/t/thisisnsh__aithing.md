# thisisnsh/aithing

⭐ 90 · Swift · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/thisisnsh/aithing) · [官网](https://aithing.dev) · 个人维护

**iPhone 上的本地个人 AI：离线检索照片、文件、日历与邮件**

运行在 iPhone 上的开源 iOS 应用，将照片、文件、日历、邮件、联系人和笔记中的内容建成本地索引，用户以自然语言提问并得到带编号来源的回答。检索采用嵌入向量与词匹配结合、代码执行过滤的流程；写操作需逐条审批。模型以 4-bit MLX 格式在设备内运行，无账号、无服务器、可离线。需 iOS 26 设备并经 Xcode 自行构建，暂无 iPad/Mac/Android 版本，邮件仅支持 Gmail。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 照片/文件/日历/邮件等模块化 Things，各自可开关并限定可改范围
- 本地 4-bit MLX 模型（EmbeddingGemma 2、Qwen3.5 系列）+ SHA-256 校验下载
- 回答带编号来源；写操作走审批清单与复检机制
- 支持连接 Ollama、OpenAI 格式服务器或 ChatGPT（beta）处理非个人问题

## 适用场景

- 离线用自然语言查找手机里的照片和文档
- 查自己邮箱/日历中的行程、截止日期与待回复的人
- 自动整理重复照片、命名扫描件、发现日程冲突

## 场景标签

`AI 助手` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L17: We turned it around. Your life stays where it is, and the intelligence moves in. AI Thing runs open models on your 
> L63: 2. **You ask.** The model on your iPhone turns the question into dates and search words.
> L96: All four are 4-bit and run with MLX. Each download is checked against a known SHA-256. You can also import other ML

## 星数曲线

```mermaid
xychart-beta
    title "thisisnsh/aithing 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-01"]
    y-axis "stars" 89 --> 91
    line [90, 90]
```

2026-12-27 90 → 2027-01-01 90（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `96cd24868059` · [字段定义](../../DATASET.md)*
