# ziv/inhouse

⭐ 5 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ziv/inhouse) · [官网](https://inhouse.email/) · 个人维护

**用本地 LLM 过滤与分析 Gmail 的桌面邮件客户端**

面向 Gmail 用户的桌面邮件阅读器：将邮件下载到本地数据库后，用本地运行的小模型对每封邮件回答六个预设问题（类别、是否需行动、截止日期、金额、重要性、一句话摘要），并据此提供过滤、阅读和对话式提问。用户可编辑、增删问题（最多 12 个，六种答案类型），改问题需重新分析全部邮件。仅支持 macOS Apple Silicon，处于早期开发阶段，只读访问 Gmail，不发送或修改邮箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地模型逐封分析邮件，邮件文本不发送到任何 AI 服务
- 六个内置问题可编辑，支持六种答案类型，最多 12 个问题
- 按模型答案过滤邮件，并提供对当前过滤结果的对话提问
- 下载的模型文件经 SHA-256 校验，支持断点续传

## 适用场景

- 在本地对 Gmail 邮件按类别、重要性、截止日期做过滤
- 查找需要回复或付费的邮件
- 在不联网使用 AI 服务的前提下整理邮箱

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: A desktop mail reader that sorts your Gmail with a language model running on
> L6: Inhouse downloads your mail to a local database, asks a small local model a
> L13: Your mail is read from Gmail and stays on your computer. No mail text is sent

## 星数曲线

```mermaid
xychart-beta
    title "ziv/inhouse 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-11"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-06 4 → 2026-12-11 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `94c27d48631f` · [字段定义](../../DATASET.md)*
