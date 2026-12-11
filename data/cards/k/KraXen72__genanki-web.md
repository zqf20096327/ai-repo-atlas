# KraXen72/genanki-web

⭐ 3 · TypeScript · GPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/KraXen72/genanki-web) · [官网](https://kraxen72.github.io/genanki-web/) · 个人维护

**浏览器内验证 LLM 生成的 TOML 并构建 Anki 卡组的工具**

纯前端工具：用户把模板附带的 prompt 发给任意 LLM，让 LLM 将笔记写成 TOML，粘贴回本工具后，它用 JSON Schema 与正则校验 TOML、按来源分牌组、保留笔记 ID 以支持更新，再经 Web Worker 调用 Pyodide 运行固定版本的 Python genanki 库生成 .apkg 并本地下载。数据全部留在浏览器内存，支持离线保存（约 25 MB）。附带的俄语词汇模板对接 Wiktionary/OpenRussian 做重音、动词体等批量检查。开发者需 Node 24 + pnpm 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内完成 TOML 校验与 .apkg 打包，无需服务器
- 笔记 ID 跨修正保留，重新导入可更新既有 Anki 笔记
- 俄语词汇模板对接 Wiktionary/OpenRussian 做重音、动词体、文本质量检查
- 支持 Save offline 离线运行，数据仅存于内存

## 适用场景

- 把在 YouTube/Netflix 里遇到的词汇让 LLM 整理成 Anki 卡组
- 批量导入语言学习笔记并自动检查词典一致性
- 在手机浏览器上生成并导入 AnkiDroid 卡组

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L5: Generate Anki decks (`.apkg`) fully in your browser (even on your phone!). An LLM writes the notes as TOML, and gena
> L51: The browser validates the TOML and maps it onto Anki fields. Then a Web Worker runs `genanki` through Pyodide and b

## 星数曲线

```mermaid
xychart-beta
    title "KraXen72/genanki-web 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `fada93cff157` · [字段定义](../../DATASET.md)*
