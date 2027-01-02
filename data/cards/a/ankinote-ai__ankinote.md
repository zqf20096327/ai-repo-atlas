# ankinote-ai/ankinote

⭐ 17 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ankinote-ai/ankinote) · 组织维护 · 中文 README

**给语言与理科学习者：AI 生成成品 Anki 卡片并存入牌库**

AnkiNote 是 bring-your-own-key 的 AI 制卡工具：输入单词、短语、句子或理科题目，生成含释义、例句、插图、音频与逐步解答的成品 Anki 卡片并直接保存。提供 Web 界面、CLI 与 AI Agent 技能三种使用方式，支持四种卡片模式与多语言释义对。通过 AnkiConnect 写入 Anki Desktop，或在服务器上以内置 Anki 配合 AnkiWeb 同步运行；API key 存于本地配置文件，未内置登录机制，需自管网络边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种卡片模式（Word/Phrase/Sentence/Knowledge），含 MathJax 公式与插图生成
- 通过 AnkiConnect 直写 Anki Desktop，或内置 Anki 配合 AnkiWeb 同步自托管
- CLI 可批量生成卡片，提供 skill install 供 Claude Code 等 Agent 调用
- 提供 Docker 多架构镜像与 Setup Wizard 引导配置

## 适用场景

- 阅读外文材料时圈选生词，批量生成带释义与音频的单词卡
- 把做错的数理题目拍照转成含解题步骤的知识卡
- 在家庭服务器/NAS 上自托管，手机随时制卡复习

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L16: **Make every flashcard worth your time.** Making one takes seconds, and each card earns the reviews it costs. **Ank
> L79: 1. **AI Provider** — Paste a single Gemini API key (covers text, images, and speech; in mainland China, an Alibaba 

## 星数曲线

```mermaid
xychart-beta
    title "ankinote-ai/ankinote 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-27", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-04 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4d9829f666a3` · [字段定义](../../DATASET.md)*
