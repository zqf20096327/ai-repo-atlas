# dsAI-Q/locmodel-downloader

⭐ 45 · C# · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/dsAI-Q/locmodel-downloader) · 个人维护 · 中文 README

**给本地模型运行器用的多源模型下载工具（Windows）**

面向 LocModel 等本地模型运行器的 Windows 下载工具：从 HuggingFace、魔塔 ModelScope、C站 Civitai 三站获取模型文件，全部经 aria2c 多线程下载，支持断点续传、三来源混合批量队列、粘贴链接自动识别来源、.gguf 主体自动附带 mmproj 与分片、图片/视频模型三件套配方下载，以及下载后按大小或 sha256 校验。提供 Releases 便携包与单文件 C# 源码构建路径；限制包括不支持 32 位系统、长路径失败、仅认 LocModel 内置 10 条图片/视频管线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三来源混排批量队列，粘贴链接自动识别来源站点
- aria2c 多线程下载，断点续传，下载后 sha256 校验
- .gguf 主体自动配齐 mmproj 与多分片；图片/视频模型三件套配方下载
- 可下载任意仓库文件，ComfyUI 等工具的模型也能使用

## 适用场景

- 为 LocModel 下载本地大模型与多模态模型文件
- 从 HuggingFace/魔塔/C站 批量排队下载并校验模型完整性
- 接管 LocModel 未完成的 .part 下载并用 aria2 续传

## 场景标签

 · 领域:AI 基础设施/模型获取工具

## 证据(README 行号)

> L3: 给 LocModel 这类本地模型运行器配的模型下载工具（Windows）。可以同时从 **HuggingFace、魔塔 ModelScope、C站 Civitai** 三站下载，全部走 `aria2c` 多线程，支持断点续传、批量
> L22: - **不只给 LocModel 用**：主界面可以勾选任意文件；队列里 `repo :: *` 下载整个仓库（不限扩展名），ComfyUI 等工具的模型也能用它下；下载目录可改成任意路径

## 星数曲线

```mermaid
xychart-beta
    title "dsAI-Q/locmodel-downloader 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 48
    line [14, 16, 19, 20, 22, 23, 25, 27, 28, 29, 30, 31, 32, 36, 40, 45]
```

2026-12-03 14 → 2027-01-01 45（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `04de45ecc6eb` · [字段定义](../../DATASET.md)*
