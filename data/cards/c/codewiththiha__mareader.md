# codewiththiha/mareader

⭐ 176 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/codewiththiha/mareader) · [官网](mareader.vercel.app) · 个人维护

**离线优先的 PDF/EPUB 阅读器，附带词汇学习与 AI 查词**

基于 Rust/egui 的桌面阅读器，支持 PDF、EPUB、纯文本、Markdown 与漫画压缩包，最多四窗格并排阅读。内置词汇分级高亮、词典与 AI 查词（每个 AI 任务可指定模型与备用模型）、主动/反应式学习卡片与判分，以及本地神经语音朗读。书籍、笔记与阅读历史保留在本机，无需账号。通过 Release 安装包分发，macOS 包未签名，也提供 Rust 源码构建路径。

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

- PDF/EPUB/文本/Markdown/CBZ 等格式同窗阅读，最多四窗格并排
- 词汇按级别高亮，词典缺失时可调用 AI 生成释义卡
- 主动/反应式学习模式，AI 判分按语义而非同义词
- 本地神经语音朗读，朗读时页面跟随语音高亮

## 适用场景

- 一边读英文原版书一边积累并复习生词
- 同屏对照多本书或做参考资料阅读
- 离线听书并跟随语音定位当前句子

## 场景标签

`语音合成` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L11:  Read your way. PDF, EPUB and more, in single pages, spreads or a continuous scroll. Keep up to four books open sid
> L27: Words above your level are shaded as you read. A click opens the dictionary, or the AI when the dictionary has noth
> L88: Choose a macOS, Windows, or Linux build from the latest release, or browse all releases. Every release carries a `S

## 星数曲线

```mermaid
xychart-beta
    title "codewiththiha/mareader 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 135 --> 179
    line [138, 143, 145, 147, 150, 154, 156, 157, 159, 161, 164, 165, 169, 170, 172, 173, 174, 176, 176]
```

2026-11-26 138 → 2026-12-25 176（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dc1142a04551` · [字段定义](../../DATASET.md)*
