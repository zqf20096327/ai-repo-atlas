# depthsky2016/filewise

⭐ 26 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/depthsky2016/filewise) · [官网](https://filewise.gatheon.com) · 个人维护 · 中文 README

**开源 Mac 文件整理器：读取文件内容自动提议重命名**

macOS 菜单栏/文件管理应用，读取 PDF、Office、文本、扫描件与截图内容后按「时间+主体+类型+事由」生成重命名提议，以表格呈现，用户勾选后才执行，支持一键撤销；不删除文件。默认本地运行 Qwen3.5-4B（约 2.7GB GGUF，首启下载），也可用 Apple Intelligence 或自装 Ollama。需要 Apple silicon 与 macOS 14+。官网提供 brew 安装包与 GitHub Releases。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取文件内容生成重命名提议，无需编写规则
- 扫描件与截图经 macOS Vision 框架识别中英文文字
- 勾选确认制+撤销日志，只重命名和移动、不删除文件
- 支持本地 GGUF 模型、Apple Intelligence 与 Ollama 三种后端

## 适用场景

- 整理下载文件夹里命名混乱的扫描件和截图
- 批量给手机导出的文档按内容起名
- 不开账号、不上传文件的本地隐私场景下整理文件

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L39: - Names files from their content. PDFs, Office documents and text files are read directly; scans and screenshots go
> L45: - Works as an everyday file manager too: tabs, dual panes, search, preview. Once you turn on the content index in S
> L127: The default model is Qwen3.5-4B (Q4_K_M, about 2.7 GB), licensed under Apache-2.0, from the Qwen team at Alibaba C

## 星数曲线

```mermaid
xychart-beta
    title "depthsky2016/filewise 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-24", "2026-12-25"]
    y-axis "stars" 10 --> 27
    line [11, 13, 14, 15, 18, 20, 21, 23, 25, 26, 26]
```

2026-11-30 11 → 2026-12-25 26（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e2dc1fc422b4` · [字段定义](../../DATASET.md)*
