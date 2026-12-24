# Mohammad-Hasan-Kaman/kaman-ai-translator

⭐ 87 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Mohammad-Hasan-Kaman/kaman-ai-translator) · [官网](https://mhkaman.com) · 个人维护

**整本 PDF/EPUB 书籍 AI 翻译的 Windows 桌面应用**

面向长文档的 Windows 桌面翻译应用：支持 PDF/EPUB 整本书翻译，覆盖波斯语、英语、阿拉伯语、法语间 12 个方向。核心机制包括提取书籍结构、全书术语表保持一致性、草稿后按确定性检查结果对可疑段落追加复核请求、逐页保存支持暂停续翻与配额中断恢复；扫描/损坏页回退为图片读取。无自有服务器，用户自带 API key，密钥以 Windows DPAPI 加密存储；对被过滤地区提供可选内置安全连接（仅用于应用自身请求）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整本书/页区间/单页翻译，逐页保存，可暂停续翻
- 全书术语表与结构模板保持术语与人名一致
- 草稿+定向复核的质量流水线，干净段落不产生第二次请求
- 支持 Gemini、Claude 及任意 OpenAI 兼容服务器（含 Ollama/LM Studio 本地运行）

## 适用场景

- 把整本 PDF/EPUB 技术书或小说译成波斯语/阿拉伯语等
- 在需要术语一致性的长文档翻译中保持全书词汇统一
- 配额受限环境下逐页断点续翻不丢进度
- 用本地 Ollama/LM Studio 让翻译请求不出本机

## 场景标签

 · 领域:翻译/文档处理

## 证据(README 行号)

> L9: **Translate a whole PDF or EPUB book — one page or the entire book — between Persian, English, Arabic and French, us
> L22: modes: it extracts the book's structure, translates section by section
> L87: - **Google Gemini**, **Anthropic Claude**, or **any

## 星数曲线

```mermaid
xychart-beta
    title "Mohammad-Hasan-Kaman/kaman-ai-translator 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 71 --> 87
    line [72, 73, 74, 75, 76, 77, 80, 82, 83, 86]
```

2026-11-25 72 → 2026-12-24 86（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `c2f5fe591cce` · [字段定义](../../DATASET.md)*
