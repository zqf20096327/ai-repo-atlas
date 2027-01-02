# codewiththiha/mareader

⭐ 182 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/codewiththiha/mareader) · [官网](https://mareader.vercel.app) · 个人维护

**面向英语学习者的 PDF/EPUB 阅读器，含词汇学习与 AI 释义**

基于 Rust/egui 构建的桌面电子书阅读器，支持 PDF、EPUB、纯文本、Markdown 与漫画压缩包（CBZ/CB7/CBR/RAR），最多四窗格并排阅读。核心机制：按用户词级水平对生词着色，点击可查词典或 AI 释义；学习模式分 Proactive（预扫描生词生成卡片）与 Reactive（阅读中即时回忆作答）两种，由 AI 判分。朗读支持 Kokoro、Piper 等本地神经语音引擎。书籍、笔记与历史数据仅存本地，无需账号。macOS 安装包未签名，需手动放行；可从源码用 Rust 工具链构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF/EPUB/漫画压缩包等多格式同窗阅读，最多四窗格并排
- 按词级水平着色生词，点击查词典或 AI 释义
- Proactive/Reactive 两种学习模式，AI 判分并按词缓存卡片
- 本地神经语音朗读（Kokoro/Piper/Kitten/Phonon），逐句高亮跟随

## 适用场景

- 边读英文书边积累生词并复习
- 同时对照阅读多本书籍或文档
- 离线朗读听书
- 本地保存书籍与笔记，不依赖账号

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L4:  A PDF and EPUB reader with vocabulary and study tools that help new words stick.
> L11:  Read your way. PDF, EPUB and more, in single pages, spreads or a continuous scroll. Keep up to four books open sid
> L25: Words above your level are shaded as you read. Click one to open its dictionary entry, or an AI explanation when th

## 星数曲线

```mermaid
xychart-beta
    title "codewiththiha/mareader 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 152 --> 184
    line [154, 156, 157, 159, 161, 164, 165, 169, 170, 172, 173, 174, 176, 178, 180, 181, 182, 182]
```

2026-12-04 154 → 2027-01-02 182（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `457c4367989a` · [字段定义](../../DATASET.md)*
