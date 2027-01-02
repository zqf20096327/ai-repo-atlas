# yaojingang/yao-open-tools

⭐ 90 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yaojingang/yao-open-tools) · 个人维护 · 中文 README

**本地优先的开发者小工具集合：AI 用量统计、截图、翻译、转写与诊断**

一个多工具仓库，每个子目录是独立可运行的 CLI、浏览器扩展或本地 Web 应用：TokKit 统计 AI 编码 token 与成本并写入本地 SQLite；tokscr/toktra 是 Chrome 扩展做截图与英译中；vidbrief 包装 yt-dlp 做视频转写并调用配置的 AI provider 生成报告；TokChat 为自托管 AI 对话与知识库应用；另有文档管理、短链接、投票、内存诊断与磁盘清理工具。设计原则为本地优先、隐私透明、高风险操作显式触发；各工具安装方式不同，分别以 Python、Node.js、PHP、Rust 实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TokKit 从本地日志/导出/代理记录提取 AI 编码用量，按 exact/partial/estimated 区分精度并写入 SQLite
- vidbrief 包装 yt-dlp：下载视频、提取字幕或转写音频，用配置的 AI provider 生成 Markdown 报告
- tokscr 截图全程本地完成不上传；toktra 支持 PDF 双栏对照翻译与本地缓存
- Scai 磁盘扫描默认不删除文件，输出风险分类与清理建议

## 适用场景

- 统计我的 AI 编码 token 和成本到底花在哪里
- 把课程、访谈视频转成 transcript 并生成可归档的报告
- 阅读英文网页和论文 PDF 时获得中文对照译文
- 诊断 Mac/Linux 卡顿或分析磁盘空间占用

## 场景标签

`语音识别` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Yao 的开源小工具集合，面向本地优先的 AI 编码、开发者效率、终端诊断、网页截图、网页/PDF 翻译、视频转写和磁盘空间分析等日常工作流。
> L13: - AI 编码使用量、模型成本、终端来源和工具覆盖率的本地统计。
> L22: 这个仓库的默认取向是本地优先：能在本机完成的采集、分析、渲染和导出，优先不依赖远程服务；必须调用外部服务时，应清楚说明数据路径、凭据来源和隐私边界。

## 星数曲线

```mermaid
xychart-beta
    title "yaojingang/yao-open-tools 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 89 --> 91
    line [90, 90]
```

2026-12-04 90 → 2027-01-02 90（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5ce8bc6569a0` · [字段定义](../../DATASET.md)*
