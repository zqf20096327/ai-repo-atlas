# riponcm/Jharu

⭐ 97 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/riponcm/Jharu) · [官网](https://jharu.matily.org) · 个人维护

**面向开发者的开源磁盘清理与存储分析工具，覆盖 macOS/Windows**

基于 Tauri 的桌面应用，扫描并分类开发工具留下的缓存与残留数据：ML 模型缓存（区分已加载与从未加载的模型）、25+ 种包管理器缓存位置、Python 虚拟环境重复、Git worktree 残留、构建产物目录、AI 编码助手缓存与历史、重复文件、Windows MSIX 应用沙箱数据及系统级空间项（休眠文件、还原点、Docker）。所有删除进入回收站并保留日志，支持一键恢复；每项带安全评级与原因说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐个列出 Hugging Face/Ollama/PyTorch 等下载的模型，区分已加载与从未加载
- 扫描 25+ 个开发者与 ML 缓存位置，带安全评级与过期检测
- Git worktree 通过与 git 主分支比对，仅预选已合并且干净的项
- 所有清理进入回收站并保留 trash-log.jsonl 日志，支持一键恢复

## 适用场景

- 下载大量模型后释放被占用的磁盘空间
- 清理 npm/pip/conda 等包管理器缓存
- 整理 AI 编码助手留下的缓存与旧会话文件
- 查找项目中的重复文件与构建产物

## 场景标签

 · 领域:开发者工具/系统维护

## 证据(README 行号)

> L30: Jharu is a desktop disk cleanup app built specifically for software developers and machine learning engineers. Gene
> L34: - Disk full after downloading machine learning models with Hugging Face, Ollama, PyTorch, or Whisper
> L107: Finds what AI coding assistants leave behind, tool by tool: Claude Code and the Claude desktop app, OpenAI Codex, 

## 星数曲线

```mermaid
xychart-beta
    title "riponcm/Jharu 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 84 --> 98
    line [85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 97, 97]
```

2026-11-26 85 → 2026-12-25 97（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 low · 依据 README sha `33854aeff58a` · [字段定义](../../DATASET.md)*
