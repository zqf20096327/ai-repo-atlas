# sure-scale/doc-haus

⭐ 83 · TypeScript · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/sure-scale/doc-haus) · [官网](https://doc.haus) · 组织维护

**本地运行的法律文档 AI 工作区：文档不出本机生成修订稿**

基于 OpenCode 的本地法律文档工作区：将文档上传到 matter 中，支持基于来源的问答，生成草稿与红线修订（redline），以 Word 跟踪修订形式交付给律师审阅，README 明确生成结果需专业人士复核。安装脚本一键启动，依赖 Bun 与文档工具链（Deno、Python、markitdown、Poppler、Tesseract、LibreOffice Writer），提供 Word 插件做文档回存与写锁，docker compose 可本地容器化运行，声明为本地自托管配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档保留在本地磁盘，红线修订以 Word tracked changes 返回
- 基于 OpenCode fork，可选用本机 Claude Code 作为引擎
- Word 插件保存回 doc.haus 并带版本检查与写锁
- docker compose 本地容器运行，web 端口仅发布在 loopback

## 适用场景

- 在本地管理案件文档并向其提问有出处的答案
- 生成待律师审阅的红线修订稿
- 通过 Word 插件在 Word 内编辑并保存回工作区

## 场景标签

`文档问答` `AI 写作` `知识库管理` · 领域:内容生成

## 证据(README 行号)

> L3: A local legal-document workspace built on OpenCode.
> L4: Upload documents into matters, ask source-grounded questions, and prepare drafts
> L5: and redlines for lawyer review. Generated work requires professional review.

## 星数曲线

```mermaid
xychart-beta
    title "sure-scale/doc-haus 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-19", "2026-11-25", "2026-11-27", "2026-11-30"]
    y-axis "stars" 78 --> 85
    line [80, 79, 80, 81, 82, 83, 84, 83, 83]
```

2026-10-28 80 → 2026-11-30 83（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `083719969798` · [字段定义](../../DATASET.md)*
