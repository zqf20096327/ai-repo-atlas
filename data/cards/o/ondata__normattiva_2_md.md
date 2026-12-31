# ondata/normattiva_2_md

⭐ 25 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ondata/normattiva_2_md) · [官网](https://ondata.github.io/normattiva_2_md/) · 个人维护

**将意大利法律文本转为 Markdown 供 LLM 使用的 CLI 工具**

命令行工具与 Python 库，将 normattiva.it 发布的 Akoma Ntoso XML 法律文件转换为格式化 Markdown，输出含 YAML 元数据（URL、日期、条款编号），支持按条款筛选（--art）、 legislative 修改高亮、表格与附件转换，面向需要将法规作为 LLM 上下文或 RAG 管道输入的场景。附自然语言检索功能，默认使用 Normattiva 官方搜索，自动选择时需 Exa AI API key。README 含法律效力免责声明：非官方文本。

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

- Akoma Ntoso XML→Markdown 转换，含 YAML front matter 元数据
- --art 条款级筛选与单条 URL 提取（~artN）
- 可作 CLI 或 Python 库使用（convert_url/convert_xml/search_law）
- 自然语言搜索法律，可选 Exa AI API key 用于自动选择

## 适用场景

- 把整部意大利法律喂给 LLM 做问答与分析
- 为法律 RAG 系统准备 Markdown 语料
- 按条款提取法律文本用于研究或文档

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: **Normattiva2MD** è uno strumento da riga di comando progettato per convertire documenti XML in formato **Akoma Ntos
> L25: - **📝 Ottimizzato per LLM**: Il formato Markdown è ideale per modelli linguistici di grandi dimensioni (Claude, Cha

## 星数曲线

```mermaid
xychart-beta
    title "ondata/normattiva_2_md 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-21", "2026-12-31"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-02 24 → 2026-12-31 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3f3835fdf85d` · [字段定义](../../DATASET.md)*
