# laohanyin/tiyu

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/laohanyin/tiyu) · [官网](https://github.com/laohanyin/tiyu/releases/latest) · 个人维护 · 中文 README

**本地运行的 AI 刷题自习室：PDF 变题库并 AI 复习**

FastAPI 本地单用户应用：导入 PDF 或粘贴文字，按章节提取原题或接入模型 API 生成题目与背诵卡，练习时对照原页、标记难题、错题重练，并在 AI 工作台跨题库总结错题与追问知识点。模型通过 OpenAI 兼容接口配置，支持 DeepSeek 与本机 Ollama。限制：PDF 需含可复制文字（扫描件需先 OCR），单文件上限 100 MB、每次最多提取 100 页；数据保存在未加密的 SQLite 数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 导入 PDF 提取原题或用模型 API 生成题目与背诵卡
- OpenAI 兼容接口接入任意模型，含 DeepSeek 与本机 Ollama
- AI 工作台按题库、题型、标记筛选材料后提问归纳
- 自习室窗景与本地音乐/视频可选

## 适用场景

- 把自己整理的讲义和复习资料变成可刷题的题库
- 备考时跨题库归纳错题并让 AI 追问知识点
- 医学等学科示例题的离线学习练习

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: 在本机导入 PDF 或粘贴文字，按章节整理练习。你可以提取原题，也可以接入自己的模型 API 出题。练习时对照原页、标记难题，最后在 AI 工作台里跨题库复习。
> L38: 2. **选择模型**　打开「模型 API」，填写 OpenAI 兼容接口的 Base URL、模型名称和密钥。可使用 DeepSeek 或本机 Ollama，例如 `http://127.0.0.1:11434/v1`。校验模型
> L60: - 本地单用户应用。FastAPI 监听 `127.0.0.1:8765`，不要将服务暴露到公网。题库、导入的 PDF、答题记录、分组和固定解析等保存在未加密的 `data/tiyu.db`。升级前请先停服并备份整个 data 目

## 星数曲线

```mermaid
xychart-beta
    title "laohanyin/tiyu 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d1eea703427d` · [字段定义](../../DATASET.md)*
