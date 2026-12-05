# rozx/Tsukuyomi

⭐ 49 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/rozx/Tsukuyomi) · [官网](https://tsukuyomi.rozx.moe/) · 个人维护 · 中文 README

**面向小说读者的 AI 导入、阅读与翻译工作台**

Tsukuyomi（月詠）是一个 AI 小说翻译与阅读应用：从小说网址或 TXT/Markdown/HTML/EPUB 文件提取正文并整理卷章导入书库，按段落对照原文与译文，支持整章或单段的翻译、润色、校对，同一段落可保留多模型版本。术语表、角色设定与记忆库在翻译时提供上下文，可选本地嵌入做语义检索。自带密钥（BYOK），数据保存在本机 IndexedDB，可同步到 GitHub Gist。提供网页版与 Windows/macOS/Linux Electron 桌面版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 小说网址与 TXT/Markdown/HTML/EPUB 文件导入，日文网文与轻小说有内置抓取规则
- 术语、角色与记忆库提供翻译上下文，支持本地嵌入语义检索（WebGPU 优先、WASM 回退）
- 整章任务队列：批量启动、并发控制、暂停停止与实时日志
- MCP 接入外部 Agent（如 Claude Code），分只读/翻译与编辑/完全控制三档权限

## 适用场景

- 把日文网络小说或轻小说批量翻译成中文阅读
- 导入 TXT/EPUB 小说并保持术语译名一致
- 让 Claude Code 等本地 Agent 通过 MCP 分块翻译整本书
- 多设备间通过自己的 GitHub Gist 同步书库与译文

## 场景标签

 · 领域:翻译/阅读工具

## 证据(README 行号)

> L5: **面向小说的 AI 导入、阅读与翻译工作台**
> L28: 提供小说网址，或 TXT、Markdown、HTML、EPUB 文件，月詠会检查来源、提取正文、整理卷章。确认导入方案后才写入书库，导入后还能撤销。
> L52: 接入 OpenAI 兼容接口、Gemini 和 Anthropic。翻译、校对 / 润色、术语翻译和助手可以分别指定默认模型，单本书还能单独覆盖。

## 星数曲线

```mermaid
xychart-beta
    title "rozx/Tsukuyomi 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-19", "2026-12-02", "2026-12-05"]
    y-axis "stars" 39 --> 50
    line [41, 40, 42, 43, 44, 46, 48, 49]
```

2026-11-02 41 → 2026-12-05 49（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e905ecda9298` · [字段定义](../../DATASET.md)*
