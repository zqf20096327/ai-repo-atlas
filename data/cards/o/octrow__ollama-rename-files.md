# octrow/ollama-rename-files

⭐ 48 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/octrow/ollama-rename-files) · 组织维护

**用本地 Ollama 模型按文件内容重命名混乱文件的 CLI/GUI 工具**

读取文本文件与 PDF 文本层的前若干字符，发送给本地 Ollama 模型，从回复中提取并清洗为安全文件名（小写、安全字符、≤128 字符）。先备份原件到 backup_<timestamp>/，重命名永不覆盖，只追加 -1、-2 后缀。支持按模式分组文件（new*.txt 等）、CLI 并行处理（-p 4）、桌面窗口预览待改文件。需要本地运行 Ollama 并拉取一个模型，支持远程主机 OLLAMA_HOST。仅处理文本与 PDF，跳过扫描版 PDF、二进制与空文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型处理，文件内容只发往自己的 Ollama，无需 API key
- 重命名前自动备份原件，且永不覆盖已有文件
- 桌面 GUI 预览待改名清单，CLI 支持并行与模式匹配
- 兼容任意已安装模型，自动剥离推理模型的 <think> 输出

## 适用场景

- 整理文件夹里一堆 Untitled、new、copy (3) 命名的笔记草稿
- 离线环境下批量按内容重命名文本与 PDF 文件
- 担心隐私，不想把文件内容发给云端模型

## 场景标签

 · 领域:文件管理/实用工具

## 证据(README 行号)

> L11: Rename messy files by their content with a local Ollama model.
> L85: 3. Sends the first `--context` characters of the file (of its text, for a PDF) to your Ollama model.

## 星数曲线

```mermaid
xychart-beta
    title "octrow/ollama-rename-files 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-15", "2026-11-25", "2026-12-07"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-11-07 46 → 2026-12-07 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `06a54f07baf3` · [字段定义](../../DATASET.md)*
