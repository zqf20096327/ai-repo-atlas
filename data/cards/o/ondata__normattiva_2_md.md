# ondata/normattiva_2_md

⭐ 25 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/ondata/normattiva_2_md) · [官网](https://ondata.github.io/normattiva_2_md/) · 组织维护

**将意大利法律文本转换为 LLM 可用的 Markdown 的命令行工具**

命令行工具与 Python 库，将 normattiva.it 发布的 Akoma Ntoso XML 法律文件转换为带 YAML front matter 的 Markdown，支持按条款过滤（--art）、立法修改高亮、CD 动议导出 CSV，以及基于 Exa AI API 的自然语言检索。输出结构针对 LLM 上下文与 RAG 管线组织。依赖 Python 3.7+、requests、rich；法律文本非官方版本，README 提示以官方公报为准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Akoma Ntoso XML → Markdown 转换，含 YAML 元数据 front matter
- --art 条款级过滤与 ~artN 单条 URL 提取
- CD 动议导出为 7 列 CSV
- 可选 Exa AI API 自然语言法律检索（--search）

## 适用场景

- 为法律聊天机器人或问答系统准备意大利法规语料
- 构建法律文本的 RAG 知识库
- 将单条法律条款转换为 Markdown 用于文档或研究

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: **Normattiva2MD** è uno strumento da riga di comando progettato per convertire documenti XML in formato **Akoma Ntos
> L25: - **📝 Ottimizzato per LLM**: Il formato Markdown è ideale per modelli linguistici di grandi dimensioni (Claude, Cha
> L40: - ✅ **Machine-to-machine ready** per LLM, RAG e parsing automatici

## 星数曲线

```mermaid
xychart-beta
    title "ondata/normattiva_2_md 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-21", "2026-12-24"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-25 23 → 2026-12-24 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e75fd8020cb3` · [字段定义](../../DATASET.md)*
