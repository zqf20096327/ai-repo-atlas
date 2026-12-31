# clappingmonkey/Deplexity

⭐ 35 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/clappingmonkey/Deplexity) · 个人维护

**给 Perplexity 用户离线导出对话/空间/档案的 CLI 工具**

纯 Go 编写的命令行工具，通过浏览器会话登录 Perplexity，将对话线程、空间、空间文件、生成的 artifacts 与账户资料导出为 JSON、Markdown、PDF。支持增量导出与断点续传（两阶段：先索引后取详情）、PDF 指纹按需重渲染、失败写入 manifest.json 并以非零状态退出。完全离线运行，无需 API key。需从源码（Go 1.27+/Bazel）或 Releases 预编译二进制安装；不支持对同一输出目录并发导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 导出对话、空间、空间文件与 Perplexity 生成的 artifacts 为 JSON/Markdown/PDF
- 增量备份与可恢复导出：索引缓存、PDF 指纹跳过未变更线程
- 发布附带 checksums、CycloneDX SBOM 与签名构建来源证明
- 纯 Go、零运行时依赖，无需 API key

## 适用场景

- 把 Perplexity 研究对话备份成可搜索、可版本管理的本地档案
- 定期增量备份 Perplexity 空间及附件
- 将对话渲染为带来源标注的 PDF 报告分享

## 场景标签

 · 领域:数据导出/AI 平台工具

## 证据(README 行号)

> L5: Deplexity is a CLI tool that authenticates via your browser session and exports all your Perplexity AI data into por
> L11: Perplexity AI has no official data export feature. Your research threads, curated spaces, and citation-rich answers

## 星数曲线

```mermaid
xychart-beta
    title "clappingmonkey/Deplexity 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-09", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 26 --> 36
    line [27, 28, 30, 31, 32, 33, 35, 35]
```

2026-12-02 27 → 2026-12-31 35（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a3d6393cf17f` · [字段定义](../../DATASET.md)*
