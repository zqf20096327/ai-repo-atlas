# Mahbub0001/antigravity-latex-studio

⭐ 7 · HTML · 推送 2026-12-30 · [GitHub](https://github.com/Mahbub0001/antigravity-latex-studio) · [官网](https://github.com/Mahbub0001/antigravity-latex-studio) · 个人维护

**为 Google Antigravity 提供本地 LaTeX 编辑与实时 PDF 编译预览**

以 Antigravity 插件形式运行的本地 LaTeX 工作区：通过 Tectonic XeTeX 实现秒级编译，PDF.js 内联渲染可选中文本的矢量预览，双击 PDF 反向定位源码行（SyncTeX 加离线文本匹配），每 3 秒轮询 SHA-256 保护磁盘与编辑器的编辑冲突，并可一键导出 Overleaf ZIP。支持侧边栏与独立浏览器两种模式。安装依赖 Antigravity、Python 3.10+ 与 Tectonic。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tectonic XeTeX 本地编译（约 0.3–2.5s），无需安装完整 TeX Live/MiKTeX
- PDF 双击反向搜索到源码行（SyncTeX + 离线文本匹配）
- SHA-256 磁盘同步与冲突保护（HTTP 409 机制）
- 自动检测 Bengali Unicode 字体并零配置排版

## 适用场景

- 在 Antigravity 中编写并即时编译 IEEE/ACM 论文
- 将 PDF、笔记内容转换为结构化 LaTeX 项目
- 导出 Overleaf 就绪的 ZIP 到下载目录
- 离线环境下撰写含孟加拉文的学术文档

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **A local, Overleaf-inspired AI LaTeX editor & live XeTeX previewer built for Google Antigravity.**
> L58: - **Google Antigravity** (App / IDE)
> L60: - **Tectonic XeTeX** (`winget install Tectonic.Tectonic` · `brew install tectonic` · or binary on `PATH`)

## 星数曲线

```mermaid
xychart-beta
    title "Mahbub0001/antigravity-latex-studio 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 8
    line [4, 7, 7]
```

2026-12-28 4 → 2026-12-31 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ff5d49fd741b` · [字段定义](../../DATASET.md)*
