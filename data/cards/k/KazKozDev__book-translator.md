# KazKozDev/book-translator

⭐ 149 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/KazKozDev/book-translator) · 个人维护

**用本地 LLM 翻译整本书的开源桌面应用**

Tolmach 是一个本地运行的 AI 图书翻译应用：用户上传 TXT/EPUB/PDF/DOCX，先扫描全书生成术语表供人工批准，再分块翻译并保持角色名与术语一致；润色模型的每处编辑由独立校验器对照原文检查。通过浏览器界面（Flask，localhost:5001）逐段审阅三栏对照文本，导出 TXT/PDF/EPUB。依赖同机 Ollama 与 Python 3.10+，全书本地翻译需 10–15 小时， scanned PDF 需先 OCR。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全书扫描生成术语表，跨章节锁定人名、地名与术语
- 润色编辑经独立校验器对照原文检查，拒绝漏译或删段
- 源文、初稿、可编辑终稿三栏对照审阅界面
- 本地 Ollama 模型运行，文本保留在本机（可选 Ollama Cloud）

## 适用场景

- 把英文小说整本翻译成其他语言并保持人名一致
- 手稿隐私敏感、希望文本不出本机的译者
- 翻译后逐段对照原文审阅并人工修改

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L4:  Open-source AI book translator powered by Ollama, with local models or Ollama Cloud.
> L48: Upload → Prepare → Start → Continue → Review → Download
> L88: - **Local models** keep the book on your computer. **Ollama Cloud models** (the `-cloud` ones) send text to Ollama'

## 星数曲线

```mermaid
xychart-beta
    title "KazKozDev/book-translator 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-20", "2027-01-02"]
    y-axis "stars" 138 --> 149
    line [139, 140, 141, 142, 143, 144, 146, 148, 148]
```

2026-12-03 139 → 2027-01-02 148（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a8c34a5336a7` · [字段定义](../../DATASET.md)*
