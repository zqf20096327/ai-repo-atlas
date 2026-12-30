# ttlequals0/Audicle

⭐ 114 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/ttlequals0/Audicle) · 个人维护

**自托管服务：把保存的文章转成个人播客订阅源**

以 Docker Compose 运行的自托管 Podcasting 2.0 服务：粘贴 URL 或上传文档（PDF 含扫描件、DOCX、EPUB、Markdown、文本、HTML、图片），生成含克隆语音旁白、章节、封面、LLM 摘要与 WebVTT 字幕的单集，EPUB/PDF 可按章拆分。支持发布多个独立订阅源（各自 URL、封面、密钥与保留策略），可在常见播客客户端订阅。支持 CPU（含 Apple Silicon）运行，GPU 更快但非必需；可选 Culvert relay 实现无开放端口的远程访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 克隆语音旁白生成，支持上传参考音色
- 多格式文档解析与按章拆分为多集
- 标准 RSS 播客订阅源，兼容 Pocket Casts/Overcast/Apple Podcasts
- CPU 可运行（含 Apple Silicon），GPU 容器为独立可选组件

## 适用场景

- 把长文阅读清单变成通勤时听的私人播客
- 将 EPUB/PDF 书籍按章生成有声书式订阅源
- 用自己有权使用的声音生成旁白并自托管保留隐私

## 场景标签

`语音合成` `文档解析` · 领域:内容生成

## 证据(README 行号)

> L5: Self-hosted Podcasting 2.0 service that turns saved articles into a personal podcast feed.
> L7: Paste a URL or upload a document (PDF including scanned, DOCX, EPUB, Markdown, text, HTML, or an image), wait a few 
> L23: That's what this is. No GPU? It runs on CPU too (including Apple Silicon), just slower.

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/Audicle 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-23", "2026-12-30"]
    y-axis "stars" 108 --> 115
    line [110, 109, 110, 112, 113, 114]
```

2026-12-01 110 → 2026-12-30 114（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `83cf7805d87b` · [字段定义](../../DATASET.md)*
