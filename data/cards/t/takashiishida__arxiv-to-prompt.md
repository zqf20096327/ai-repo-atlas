# takashiishida/arxiv-to-prompt

⭐ 174 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/takashiishida/arxiv-to-prompt) · 个人维护

**把 arXiv 论文源码展平为单一 LaTeX 提示词的 CLI 工具**

命令行工具：下载 arXiv 论文源文件，自动定位含 \documentclass 的主 tex 文件，通过解析 \input 与 \include 将多文件展平为单一连贯 LaTeX 源，供用户作为提示词向 LLM 提问。提供去除注释与附录的选项以缩短提示词，支持 arXiv ID 或完整 URL 输入、自动取最新版本并本地缓存。除 CLI 外提供 Python API，以 pip 包形式分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动定位主 tex 文件并解析 \input/\include 展平为单文件
- 可选移除 LaTeX 注释与附录以缩短提示词
- 本地缓存已下载论文，支持强制重新下载
- 同时提供 CLI 与 Python API 两种使用方式

## 适用场景

- 把论文 LaTeX 源码作为提示词向 LLM 提问
- 为下游工具（如幻灯片生成、符号表提取）提供展平后的论文源码
- 在 iOS 上复制论文 LaTeX 源码供 LLM 应用使用

## 场景标签

`提示工程` `文档解析` · 领域:Agent 开发

## 证据(README 行号)

> L9: A command-line tool to transform arXiv papers into a single LaTeX source that can be used as a prompt for asking LLM
> L14: pip install arxiv-to-prompt

## 星数曲线

```mermaid
xychart-beta
    title "takashiishida/arxiv-to-prompt 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-12-07"]
    y-axis "stars" 169 --> 175
    line [170, 171, 172, 173, 174, 174]
```

2026-11-07 170 → 2026-12-07 174（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e57ccc08c14f` · [字段定义](../../DATASET.md)*
